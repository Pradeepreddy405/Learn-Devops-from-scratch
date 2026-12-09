# Dockerfile – WORKDIR Instruction

## 1. What is the WORKDIR Instruction?

The `WORKDIR` instruction sets the working directory for subsequent instructions in a Dockerfile.

In simple words:

`WORKDIR` tells Docker which directory to work inside the container.

## 2. Syntax

```dockerfile
WORKDIR <directory-path>
```

### Examples

```dockerfile
WORKDIR /app
```

```dockerfile
WORKDIR /var/www/html
```

### Understanding the Syntax

- `WORKDIR` – Dockerfile instruction.
- `/app` – Working directory inside the container.
- `/var/www/html` – Another example of a working directory.

## 3. Why Do We Need WORKDIR?

Imagine you want to run a Python application inside a Docker container.

Your application contains:

- Python source code.
- Requirements file.
- Configuration files.
- Application dependencies.

You need a specific directory inside the container to store and execute your application files.

Instead of specifying the complete directory path repeatedly, you can use the `WORKDIR` instruction.

For example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app
```

Here:

- `FROM python:3.12-slim` selects the Python base image.
- `WORKDIR /app` sets `/app` as the working directory.
- If `/app` does not exist, Docker automatically creates it.

## 4. How Does WORKDIR Work?

Consider the following Dockerfile:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

CMD ["python", "app.py"]
```

Let's understand the execution step by step.

| Step | Instruction | Purpose |
|---|---|---|
| 1 | `FROM python:3.12-slim` | Selects the Python base image. |
| 2 | `WORKDIR /app` | Creates or selects `/app` as the working directory. |
| 3 | `COPY app.py .` | Copies `app.py` into `/app`. |
| 4 | `CMD ["python", "app.py"]` | Executes the Python application from `/app`. |

## 5. What Happens If We Don't Use WORKDIR?

Without `WORKDIR`, Docker uses the default working directory inherited from the base image.

You would need to specify directory paths explicitly or use commands such as `cd` when executing shell commands.

For example:

```dockerfile
FROM python:3.12-slim

RUN mkdir -p /app

COPY app.py /app/app.py

CMD ["python", "/app/app.py"]
```

Using `WORKDIR` makes the Dockerfile easier to read and maintain.

## 6. Important Points to Remember

1. `WORKDIR` sets the working directory inside the container.
2. Docker automatically creates the directory if it doesn't exist.
3. Subsequent relative paths are resolved from the current working directory.
4. Multiple `WORKDIR` instructions are allowed.
5. A relative `WORKDIR` path is resolved relative to the previous working directory.
6. `WORKDIR` does not copy application files into the container.

## 7. Interview Questions

**Q1. What is the purpose of the WORKDIR instruction?**

Answer: `WORKDIR` sets the working directory for subsequent Dockerfile instructions.

**Q2. Does WORKDIR create a directory if it doesn't exist?**

Answer: Yes. Docker automatically creates the specified directory if it does not already exist.

**Q3. Can we use multiple WORKDIR instructions in a Dockerfile?**

Answer: Yes. Each new `WORKDIR` changes the working directory for subsequent instructions.

**Q4. What happens if we don't specify WORKDIR?**

Answer: Docker uses the working directory inherited from the base image. If none is configured, the default is `/`.

**Q5. Does WORKDIR copy application files into the container?**

Answer: No. `WORKDIR` only sets the working directory. We use `COPY` or `ADD` to place application files inside the container.

## 8. Hands-on Exercise

### Step 1: Create a Dockerfile

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN touch sample.txt

CMD ["bash"]
```

### Step 2: Build the Docker Image

```bash
docker build -t workdir-demo:v1 .
```

### Step 3: Run the Container

```bash
docker run -it --name workdir-container workdir-demo:v1
```

### Step 4: Verify the Working Directory

Inside the container:

```bash
pwd
```

Expected output:

```text
/app
```

### Step 5: Verify the File

```bash
ls -l
```

Expected output:

```text
sample.txt
```

## 9. Key Takeaway

**WORKDIR = Set the Working Directory Inside the Container**

It helps organize application files and allows subsequent Dockerfile instructions to use relative paths instead of repeatedly specifying complete directory paths.