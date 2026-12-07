## Why did the industry move from physical servers to virtual machines and then to containers?

Initially, organizations used dedicated physical servers for individual applications, which resulted in hardware underutilization and increased infrastructure costs.

Virtualization solved this problem by allowing multiple virtual machines to run on a single physical server using a hypervisor. However, each VM required its own guest operating system, which introduced additional resource overhead.

Containers addressed this limitation by sharing the host operating system kernel while providing isolated application environments. This made application deployment lightweight, portable and faster.

Finally, Kubernetes emerged to automate container orchestration, scaling, self-healing and deployment across multiple servers.