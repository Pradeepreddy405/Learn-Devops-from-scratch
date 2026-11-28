# AWS Linux Network Troubleshooting – Hands-on Lab

## 1. Project Overview

This project focuses on learning Linux network troubleshooting commands used by Cloud and DevOps Engineers in real-world environments.

We will launch two Ubuntu EC2 instances in AWS and perform network connectivity, DNS resolution, port testing, IP configuration, and routing exercises.

### Objectives

- Understand network connectivity between two Linux servers.
- Troubleshoot ICMP and TCP connectivity.
- Test whether application ports are reachable.
- Understand DNS resolution.
- Perform IPv4 and IPv6 DNS lookups.
- Identify network routes and hops.
- Troubleshoot network-related issues.

---

## 2. Lab Architecture

We will use two Ubuntu EC2 instances.

| Configuration | Server 1 | Server 2 |
|---|---|---|
| Instance Name | Network-Client | Network-Target |
| Operating System | Ubuntu 24.04 | Ubuntu 24.04 |
| Instance Type | t2.micro / t3.micro | t2.micro / t3.micro |
| Role | Client | Target |
| Network | Same VPC | Same VPC |

### Architecture

```text
          AWS VPC
             |
     -------------------
     |                 |
  Server 1          Server 2
  (Client)          (Target)
     |                 |
     -------------------
       Private Network

   Network Troubleshooting
          Commands

  ping, telnet, nc, dig,
  nslookup, traceroute,
  mtr, curl, ip, ss
```

---

## 3. AWS Security Group Configuration

Create a security group named:

`Network-SG`

Configure the following inbound rules:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | My IP (/32) |
| All ICMP - IPv4 | ICMP | All | Network-SG |
| Custom TCP | TCP | 8080 | Network-SG |

Use the same security group for both instances.

**Important:** Network-SG as the source means instances associated with that security group can communicate with each other. Do not expose SSH, application, database, or Redis ports publicly.

Outbound traffic should allow the required connections for the lab.

---

## 4. Connect to Both Servers

Connect to Server 1:

```bash
ssh -i your-key.pem ubuntu@SERVER1_PUBLIC_IP
```

Connect to Server 2:

```bash
ssh -i your-key.pem ubuntu@SERVER2_PUBLIC_IP
```

Check hostname:

```bash
hostname
```

Check IP addresses:

```bash
hostname -I
```

Check network interfaces:

```bash
ip addr
```

Check routing table:

```bash
ip route
```

Record both private IP addresses.

Example:

```text
Server 1: 172.31.10.10
Server 2: 172.31.20.20
```

These are sample addresses. Use your actual private IPs.

---

## 5. Install Network Troubleshooting Utilities

Execute on both servers.

Update packages:

```bash
sudo apt update
```

Install required tools:

```bash
sudo apt install -y \
iputils-ping \
dnsutils \
traceroute \
telnet \
netcat-openbsd \
curl \
iproute2 \
mtr-tiny
```

Verify installation:

```bash
ping -V
dig -v
traceroute --version
nc -h
mtr --version
```

---

# 6. Hands-on Network Troubleshooting Tasks

## Task 1: Ping – ICMP Connectivity Testing

**Purpose:** Check whether one server can communicate with another server using ICMP.

From Server 1:

```bash
ping SERVER2_PRIVATE_IP
```

Send only four packets:

```bash
ping -c 4 SERVER2_PRIVATE_IP
```

From Server 2:

```bash
ping -c 4 SERVER1_PRIVATE_IP
```

### Understand the output

```text
4 packets transmitted, 4 received,
0% packet loss
```

Meaning:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Destination is responding to ICMP.

### Troubleshooting exercise

Temporarily remove the ICMP inbound rule from the security group.

Run ping again.

Observe the difference.

**Learning:** Understand how security groups affect ICMP connectivity.

---

## Task 2: Telnet – TCP Port Connectivity

**Purpose:** Check whether a particular TCP port is reachable on another server.

First, start a temporary web server on Server 2:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

Keep this terminal running.

From Server 1:

```bash
telnet SERVER2_PRIVATE_IP 8080
```

Expected output:

```text
Connected to SERVER2_PRIVATE_IP.
```

Exit Telnet:

```text
Ctrl + ]
quit
```

### Test an unavailable port

```bash
telnet SERVER2_PRIVATE_IP 9999
```

Expected result:

```text
Connection refused
```

The connection will fail because no service is listening on that port.

**Learning:**

- TCP connectivity.
- Port availability.
- Connection refused.
- Connection timeout.
- Security group troubleshooting.

---

## Task 3: Netcat – TCP Port Testing

**Purpose:** Test whether a remote TCP port is reachable.

From Server 1:

```bash
nc -zv SERVER2_PRIVATE_IP 8080
```

Expected:

```text
Connection to SERVER2_PRIVATE_IP 8080 port [tcp/*] succeeded!
```

Test a closed port:

```bash
nc -zv SERVER2_PRIVATE_IP 9999
```

Test with a timeout:

```bash
nc -zv -w 5 SERVER2_PRIVATE_IP 8080
```

**Learning:** Netcat is useful for testing application ports such as 22, 80, 443, 3306, 5000 and 6379.

---

## Task 4: DNS Resolution – nslookup

**Purpose:** Find the IP address associated with a domain name.

```bash
nslookup google.com
```

Find the DNS server used:

```bash
nslookup
```

Then enter:

```text
google.com
```

Exit:

```text
exit
```

Query using Google's DNS server:

```bash
nslookup google.com 8.8.8.8
```

**Learning:**

- Domain name resolution.
- DNS server information.
- DNS query responses.
- DNS troubleshooting.

---

## Task 5: DNS Resolution – getent

**Purpose:** Understand how Linux resolves hostnames using its system name-resolution configuration.

```bash
getent hosts google.com
```

Check localhost:

```bash
getent hosts localhost
```

Check DNS configuration:

```bash
cat /etc/resolv.conf
```

Check the system resolver:

```bash
resolvectl status
```

**Learning:** Understand the difference between direct DNS queries and Linux system name resolution.

---

## Task 6: DIG – IPv4 Resolution

**Purpose:** Retrieve IPv4 addresses using DNS A records.

```bash
dig google.com A
```

Get only the IP addresses:

```bash
dig +short google.com A
```

Query a specific DNS resolver:

```bash
dig google.com A @8.8.8.8
```

Query Cloudflare DNS:

```bash
dig google.com A @1.1.1.1
```

**Learning:** Understand A records and IPv4 DNS resolution.

---

## Task 7: DIG – IPv6 Resolution

**Purpose:** Retrieve IPv6 addresses using AAAA records.

```bash
dig google.com AAAA
```

Get only the IPv6 addresses:

```bash
dig +short google.com AAAA
```

Query using Google DNS:

```bash
dig google.com AAAA @8.8.8.8
```

**Learning:** Understand the difference between IPv4 and IPv6 DNS records.

---

## Task 8: DIG – Name Server Resolution

**Purpose:** Identify the authoritative name servers responsible for a domain.

```bash
dig google.com NS
```

Short output:

```bash
dig +short google.com NS
```

Query an individual name server:

```bash
dig google.com A @AUTHORITATIVE_NAMESERVER
```

Replace the placeholder with an actual name server returned by the previous command.

**Learning:**

- NS records.
- Authoritative name servers.
- DNS delegation.
- DNS query process.

---

## Task 9: DIG – Other DNS Records

### MX record

Find mail servers:

```bash
dig google.com MX
```

### TXT record

Find TXT records:

```bash
dig google.com TXT
```

### CNAME record

Check a domain's canonical name:

```bash
dig www.github.com CNAME
```

### SOA record

Check Start of Authority information:

```bash
dig google.com SOA
```

**Learning:** Understand commonly used DNS record types.

---

## Task 10: DIG +trace – DNS Resolution Flow

**Purpose:** Understand how DNS resolution moves through the DNS hierarchy.

```bash
dig +trace google.com
```

The command traces DNS resolution through:

1. Root DNS servers.
2. TLD DNS servers.
3. Authoritative name servers.
4. Final DNS response.

**Learning:** Understand root servers, TLD servers, authoritative servers and DNS resolution.

---

## Task 11: Traceroute – Network Path Analysis

**Purpose:** Identify the network hops between the source and destination.

```bash
traceroute google.com
```

Trace using the destination IP:

```bash
traceroute 8.8.8.8
```

Trace using numeric IP addresses without reverse DNS lookups:

```bash
traceroute -n google.com
```

Trace Server 2:

```bash
traceroute SERVER2_PRIVATE_IP
```

### TCP traceroute

```bash
sudo traceroute -T -p 8080 SERVER2_PRIVATE_IP
```

**Learning:**

- Network hops.
- Router communication.
- Packet travel path.
- Latency.
- Packet filtering.
- Why `* * *` appears.

---

## Task 12: MTR – Network Diagnostics

**Purpose:** Combine ping and traceroute functionality to monitor network paths.

```bash
mtr google.com
```

Report mode:

```bash
mtr -r -c 10 google.com
```

Numeric output:

```bash
mtr -n google.com
```

**Learning:**

- Packet loss per hop.
- Network latency.
- Network path analysis.
- Identifying possible network bottlenecks.

---

## Task 13: IP Address and Network Interface Commands

**Purpose:** Inspect Linux network configuration.

Display all interfaces:

```bash
ip addr
```

Display only IPv4 addresses:

```bash
ip -4 addr
```

Display only IPv6 addresses:

```bash
ip -6 addr
```

Display network interfaces:

```bash
ip link
```

Display routing table:

```bash
ip route
```

Display IPv6 routes:

```bash
ip -6 route
```

**Learning:** Understand network interfaces, IP addresses, gateways and routing tables.

---

## Task 14: IP Neighbour Table

**Purpose:** Understand how Linux maintains information about neighbouring devices.

```bash
ip neigh
```

Clear neighbour entries:

```bash
sudo ip neigh flush all
```

Display again:

```bash
ip neigh
```

Generate network traffic and inspect the table again:

```bash
ping -c 2 SERVER2_PRIVATE_IP
ip neigh
```

**Learning:** Understand ARP for IPv4 and neighbour discovery for IPv6.

---

## Task 15: SS – Listening Port and Connection Monitoring

**Purpose:** Identify listening ports and active network connections.

Display all listening TCP and UDP ports:

```bash
sudo ss -tulnp
```

Display listening TCP ports:

```bash
sudo ss -tlnp
```

Display listening UDP ports:

```bash
sudo ss -ulnp
```

Check port 8080:

```bash
sudo ss -tulnp | grep 8080
```

Display established connections:

```bash
ss -ant
```

**Learning:**

- Listening ports.
- Running services.
- TCP connections.
- Application port troubleshooting.

---

## Task 16: CURL – Application Connectivity Testing

**Purpose:** Test HTTP connectivity between two servers.

Start the Python HTTP server on Server 2 if it is not already running:

```bash
python3 -m http.server 8080 --bind 0.0.0.0
```

From Server 1:

```bash
curl http://SERVER2_PRIVATE_IP:8080
```

Check HTTP response headers:

```bash
curl -I http://SERVER2_PRIVATE_IP:8080
```

Verbose output:

```bash
curl -v http://SERVER2_PRIVATE_IP:8080
```

Check connection timing:

```bash
curl -w "\nDNS: %{time_namelookup}s\nConnect: %{time_connect}s\nTotal: %{time_total}s\n" \
-o /dev/null -s http://SERVER2_PRIVATE_IP:8080
```

**Learning:**

- HTTP connectivity.
- HTTP response codes.
- Connection timing.
- Application troubleshooting.

---

# 7. Real-Time Network Troubleshooting Scenarios

Perform these scenarios after completing the individual commands.

### Scenario 1: Ping is not working

Problem:

Server 1 cannot ping Server 2.

Troubleshooting:

```bash
ping -c 4 SERVER2_PRIVATE_IP
```

Check:

- EC2 instance status.
- Security group ICMP rules.
- Network ACL rules.
- Routing configuration.
- Destination firewall.

### Scenario 2: Application port is not reachable

Problem:

Server 1 cannot connect to port 8080 on Server 2.

Commands:

```bash
telnet SERVER2_PRIVATE_IP 8080
```

```bash
nc -zv SERVER2_PRIVATE_IP 8080
```

On Server 2:

```bash
sudo ss -tulnp | grep 8080
```

Check:

- Is the application running?
- Is it listening on the correct interface?
- Is the security group allowing TCP 8080?
- Is the operating system firewall blocking traffic?

### Scenario 3: DNS resolution is failing

Problem:

You cannot access an application using its domain name.

Commands:

```bash
nslookup google.com
```

```bash
dig google.com A
```

```bash
cat /etc/resolv.conf
```

```bash
resolvectl status
```

Check:

- DNS resolver configuration.
- DNS server availability.
- DNS records.
- Network connectivity to the resolver.

### Scenario 4: Website is not accessible

Problem:

The application is running, but the website is not accessible.

Commands:

```bash
ping DOMAIN_NAME
```

```bash
dig DOMAIN_NAME
```

```bash
traceroute DOMAIN_NAME
```

```bash
curl -v https://DOMAIN_NAME
```

Check:

- DNS resolution.
- Server availability.
- Network routing.
- Port 443 connectivity.
- Application and web server status.

### Scenario 5: Connection timeout vs Connection refused

Understand these two important errors:

| Error | Meaning |
|---|---|
| Connection refused | Destination was reachable, but the TCP connection was rejected, commonly because no service is listening |
| Connection timed out | No successful response arrived before the timeout; possible filtering, routing or connectivity issue |

---

# 8. Complete Command Reference

| Utility | Purpose |
|---|---|
| ping | ICMP connectivity |
| telnet | TCP port connectivity |
| nc | TCP/UDP connectivity testing |
| nslookup | DNS lookup |
| getent | Linux system name resolution |
| dig | Detailed DNS lookup |
| dig A | IPv4 DNS resolution |
| dig AAAA | IPv6 DNS resolution |
| dig NS | Name server lookup |
| dig MX | Mail server lookup |
| dig TXT | TXT record lookup |
| dig +trace | DNS resolution tracing |
| traceroute | Network hop analysis |
| mtr | Continuous network diagnostics |
| ip addr | IP address information |
| ip route | Routing table |
| ip neigh | Neighbour table |
| ip link | Network interface information |
| ss | Socket and port information |
| curl | HTTP/HTTPS connectivity |
| resolvectl | System DNS resolver information |

---

# 9. Final Learning Checklist

- [ ] Launch two Ubuntu EC2 instances.
- [ ] Configure AWS security groups.
- [ ] Connect to both servers.
- [ ] Install network utilities.
- [ ] Test ICMP using ping.
- [ ] Test TCP ports using Telnet.
- [ ] Test TCP ports using Netcat.
- [ ] Practice DNS lookup using nslookup.
- [ ] Understand Linux name resolution using getent.
- [ ] Practice dig A records.
- [ ] Practice dig AAAA records.
- [ ] Practice dig NS records.
- [ ] Practice MX, TXT, CNAME and SOA records.
- [ ] Understand dig +trace.
- [ ] Practice traceroute.
- [ ] Practice MTR.
- [ ] Understand ip addr and ip route.
- [ ] Understand ip neigh.
- [ ] Monitor ports using ss.
- [ ] Test application connectivity using curl.
- [ ] Troubleshoot intentional network failures.

---

# 10. What Should a Cloud/DevOps Engineer Know?

After completing this lab, you should be able to troubleshoot common networking problems involving:

1. EC2 instance connectivity.
2. Security group restrictions.
3. TCP port connectivity.
4. DNS resolution failures.
5. IPv4 and IPv6 resolution.
6. Application connectivity.
7. Network routing problems.
8. Linux network interfaces.
9. Listening ports and running services.
10. HTTP/HTTPS connectivity issues.

**Real-world application:** These commands are useful when troubleshooting Nginx, Node.js applications, MySQL, Redis, RabbitMQ, Docker containers, Kubernetes workloads and AWS EC2 instances.

**Important:** Understanding what each command tells you and how to interpret its output is more important than memorizing commands.

---

## Lab Completion

At the end of this project, you should be comfortable using Linux network troubleshooting utilities to investigate connectivity problems between servers and applications.