# Dockerfile – FROM Instruction

## 1. What is the FROM Instruction?

The `FROM` instruction specifies the **base image** from which Docker builds a new image.

In simple words:

`FROM` tells Docker where to start when building your custom Docker image.

### Syntax

```dockerfile
FROM <image>:<tag>
```

### Examples

```dockerfile
FROM ubuntu:24.04
FROM nginx:latest
FROM node:24
FROM python:3.12
```

| Component | Description |
|---|---|
| `FROM` | Dockerfile instruction |
| `ubuntu`, `nginx`, `node` | Base image names |
| `24.04`, `latest`, `24` | Image tags (versions) |

## 2. Why Do We Need FROM?

Imagine you want to run a Node.js application inside a Docker container.

Your application requires:
1. An operating system environment.
2. Node.js runtime.
3. npm package manager.
4. Application source code.
5. Application dependencies.

Instead of installing everything manually, we can start with an existing Node.js base image.

```dockerfile
FROM node:24
```

This base image already provides a Node.js runtime and npm package manager.

**Important:** The base image provides the initial environment. It does not automatically contain your application code or application-specific dependencies.

## 3. How Does FROM Work?

Consider the following Dockerfile:

```dockerfile
FROM node:24

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["node", "app.js"]
```

### Understanding Each Instruction

| Step | Instruction | Purpose |
|---|---|---|
| 1 | `FROM node:24` | Selects the Node.js base image. |
| 2 | `WORKDIR /app` | Sets the working directory. |
| 3 | `COPY package*.json ./` | Copies package files. |
| 4 | `RUN npm install` | Installs application dependencies. |
| 5 | `COPY . .` | Copies application source code. |
| 6 | `CMD ["node", "app.js"]` | Defines the default startup command. |

### Execution Flow

```text
Node.js Base Image
        |
        v
Set Working Directory
        |
        v
Copy package.json
        |
        v
Install Dependencies
        |
        v
Copy Application Code
        |
        v
Build Custom Docker Image
        |
        v
Run Container
```

## 4. Commonly Used Base Images

| Base Image | Purpose |
|---|---|
| `ubuntu:24.04` | General-purpose Linux environment |
| `alpine:3.21` | Lightweight Linux environment |
| `nginx:latest` | Nginx web server |
| `node:24` | Node.js applications |
| `python:3.12-slim` | Python applications |
| `mysql:8.0` | MySQL database |
| `redis:7` | Redis database |
| `openjdk:21` | Java applications |

*Note: These are example tags. Check image availability and maintenance status before using them.*

## 5. Examples of FROM Instruction

### Example 1: Ubuntu Base Image

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

CMD ["bash"]
```

Explanation:
- Starts with Ubuntu 24.04.
- Updates package information.
- Installs curl.
- Starts Bash when the container runs.

### Example 2: Python Base Image

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

Explanation:
- Starts with a Python environment.
- Creates `/app` as the working directory.
- Copies and installs dependencies.
- Copies application code.
- Starts the Python application.

### Example 3: Nginx Base Image

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html