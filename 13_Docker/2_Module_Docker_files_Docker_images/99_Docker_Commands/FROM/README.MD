# Dockerfile – FROM Instruction

## 1. What is the FROM Instruction?

The `FROM` instruction specifies the **base image** from which Docker builds a new image.

In simple words:

`FROM` tells Docker where to start when building your custom Docker image.

Every Dockerfile must begin with a `FROM` instruction unless it uses a special syntax such as `ARG` before `FROM` or builds a scratch image.

### Syntax

```dockerfile
FROM <image>:<tag>
```

### Examples

```dockerfile
FROM ubuntu:24.04
```

```dockerfile
FROM nginx:latest
```

```dockerfile
FROM node:24
```

### Understanding the Syntax

| Component                 | Description            |
| ------------------------- | ---------------------- |
| `FROM`                    | Dockerfile instruction |
| `ubuntu`, `nginx`, `node` | Base image names       |
| `24.04`, `latest`, `24`   | Image tags (versions)  |

---

## 2. Why Do We Need the FROM Instruction?

Imagine you want to run a Node.js application inside a Docker container.

Your application requires:

1. A Linux environment.
2. Node.js runtime.
3. npm package manager.
4. Application source code.
5. Required application dependencies.

Instead of creating an operating system environment and installing everything manually, you can start with an existing Node.js base image.

For example:

```dockerfile
FROM node:24
```

This base image already provides:

- A Linux-based environment.
- Node.js runtime.
- npm package manager.

Now you can focus on adding your application code and installing its dependencies.

**Important:** The base image provides the initial environment. It does not automatically contain your application code or application-specific dependencies.

---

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

Let's understand the execution step by step.

| Step | Instruction              | Purpose                                                |
| ---- | ------------------------ | ------------------------------------------------------ |
| 1    | `FROM node:24`           | Starts with the Node.js base image.                    |
| 2    | `WORKDIR /app`           | Creates or selects the working directory.              |
| 3    | `COPY package*.json ./`  | Copies package files into the image.                   |
| 4    | `RUN npm install`        | Installs application dependencies.                     |
| 5    | `COPY . .`               | Copies the remaining application files.                |
| 6    | `CMD ["node", "app.js"]` | Defines the default command when the container starts. |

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
Create Custom Docker Image
        |
        v
Run Container
```

---

## 4. What Happens If We Don't Use FROM?

Imagine you want to create a Docker image for a Python application.

Without a base image, you would need to build the required environment yourself, including the operating system userspace, Python runtime, package manager, and other required components.

For example, you could start with:

```dockerfile
FROM python:3.12-slim
```

This provides a Python environment without requiring you to install Python from scratch.

**Remember:** Docker does not automatically provide Node.js, Python, Java, or other application runtimes. You need to select a suitable base image or install the required runtime yourself.

---

## 5. Commonly Used Base Images

| Base Image         | Purpose                           |
| ------------------ | --------------------------------- |
| `ubuntu:24.04`     | General-purpose Linux environment |
| `alpine:3.21`      | Lightweight Linux environment     |
| `nginx:latest`     | Nginx web server                  |
| `node:24`          | Node.js applications              |
| `python:3.12-slim` | Python applications               |
| `openjdk:21`       | Java applications                 |
| `mysql:8.0`        | MySQL database                    |
| `redis:7`          | Redis database                    |

Note: Tags shown here are examples. Always check the available tags and choose a maintained version appropriate for your application.

---

## 6. Understanding FROM with Multiple Examples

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
- Copies Python dependencies.
- Installs the dependencies.
- Copies application code.
- Starts the Python application.

### Example 3: Nginx Base Image

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html
```

Explanation:

- Starts with the Nginx base image.
- Copies our custom HTML file into the Nginx web root.
- Nginx serves our custom web page when the container starts.

---

## 7. Important Points to Remember

1. `FROM` defines the starting point of a Docker image build.
2. A base image can contain an operating system userspace, application runtime, tools, or preconfigured services.
3. You do not need to install everything manually if a suitable base image already exists.
4. You can customize the base image using instructions such as `RUN`, `COPY`, `ADD`, and `ENV`.
5. You can use multiple `FROM` instructions when implementing multi-stage builds.
6. `FROM scratch` is a special option used to start an image without a conventional base image.
7. Avoid blindly using `latest` in production. Prefer controlled, tested image versions.

---

## 8. Interview Questions

**Q1. What is the purpose of the FROM instruction in Dockerfile?**

Answer: The `FROM` instruction specifies the base image used to build a new Docker image. It provides the initial environment required for our application.

**Q2. Is FROM mandatory in a Dockerfile?**

Answer: A Dockerfile normally requires a `FROM` instruction. An exception is a Dockerfile that starts from `scratch` or uses permitted syntax directives and build arguments before `FROM`.

**Q3. Can we use multiple FROM instructions in a Dockerfile?**

Answer: Yes. Multiple `FROM` instructions are commonly used in multi-stage builds to separate build-time dependencies from the final runtime image.

**Q4. What is FROM scratch?**

Answer: `FROM scratch` starts a completely empty image. It is useful for creating minimal images, particularly for statically compiled applications.

**Q5. What is the difference between an image and a base image?**

Answer:

- A base image is the starting image used during a Docker build.
- A custom image is the resulting image created after applying additional Dockerfile instructions.

**Q6. What happens when we use FROM ubuntu:24.04?**

Answer: Docker uses the Ubuntu 24.04 image as the starting point for building our custom image. We can then install packages, copy application files, configure the environment, and define the startup command.

---

## 9. Hands-on Exercise

Create a Dockerfile using Ubuntu as the base image.

### Step 1: Create a Dockerfile

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl

CMD ["bash"]
```

### Step 2: Build the Docker Image

```bash
docker build -t my-ubuntu:v1 .
```

### Step 3: Verify the Image

```bash
docker images
```

### Step 4: Run the Container

```bash
docker run -it --name ubuntu-container my-ubuntu:v1
```

### Step 5: Verify the Environment

Inside the container:

```bash
cat /etc/os-release
```

```bash
curl --version
```

### Expected Learning Outcome

After completing this exercise, you should understand:

- How Docker selects a base image.
- How the `FROM` instruction initializes an image build.
- How additional packages can be installed on top of a base image.
- How a custom Docker image is created and executed.

---

## 10. Key Takeaway

**FROM = Starting Point of Your Custom Docker Image**

Instead of building an application environment completely from scratch, we select an existing base image and customize it according to our application requirements.

Dockerfile instructions such as `RUN`, `COPY`, `WORKDIR`, `ENV`, and `CMD` help us extend and configure that starting environment.
