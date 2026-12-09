# Dockerfile – RUN Instruction

## 1. What is the RUN Instruction?

The `RUN` instruction executes commands during the Docker image build process.

In simple words:

`RUN` tells Docker to execute commands while building the Docker image.

These commands can install packages, create directories, update software, install application dependencies, and configure the image.

## 2. Syntax

```dockerfile
RUN <command>
```

### Examples

```dockerfile
RUN apt-get update
```

```dockerfile
RUN apt-get install -y curl
```

```dockerfile
RUN pip install flask
```

### Understanding the Syntax

- `RUN` – Dockerfile instruction.
- `apt-get update` – Command to update Ubuntu package information.
- `apt-get install -y curl` – Installs curl.
- `pip install flask` – Installs the Flask Python package.

## 3. Why Do We Need RUN?

Imagine you want to run a Python Flask application inside a Docker container.

Your application requires:

- Python runtime.
- Flask framework.
- Additional Python dependencies.
- Application source code.

Suppose you have selected a Python base image:

```dockerfile
FROM python:3.12-slim
```

Although this image provides Python and pip, it does not automatically contain Flask or your application's other dependencies.

You need to install those dependencies during the image build process.

For example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN pip install flask
```

Here:

- `FROM` selects the Python base image.
- `WORKDIR` sets the working directory.
- `RUN pip install flask` installs Flask while building the Docker image.

## 4. How Does RUN Work?

Consider the following Dockerfile:

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

RUN apt-get update

RUN apt-get install -y curl

CMD ["bash"]
```

Let's understand the execution step by step.

| Step | Instruction | Purpose |
|---|---|---|
| 1 | `FROM ubuntu:24.04` | Selects the Ubuntu base image. |
| 2 | `WORKDIR /app` | Sets `/app` as the working directory. |
| 3 | `RUN apt-get update` | Updates package information. |
| 4 | `RUN apt-get install -y curl` | Installs curl inside the image. |
| 5 | `CMD ["bash"]` | Defines the default startup command. |

**Important:** The commands executed through `RUN` happen during image building, not every time the container starts.

## 5. Understanding RUN with Multiple Commands

You can execute multiple commands using a single `RUN` instruction.

Example:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y curl wget
```

Here:

- `apt-get update` updates package information.
- `&&` executes the next command only if the previous command succeeds.
- `apt-get install -y curl wget` installs curl and wget.

### Why Combine Commands?

Each `RUN` instruction can create an image layer.

Combining related commands can reduce unnecessary image layers.

A common production pattern is:

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y curl wget && \
    rm -rf /var/lib/apt/lists/*
```

This installs the packages and removes the downloaded package indexes to reduce image size.

## 6. Difference Between RUN and CMD

Both instructions execute commands, but they serve different purposes.

| RUN | CMD |
|---|---|
| Executes during image building. | Defines the default command when a container starts. |
| Used to install packages and dependencies. | Used to start an application or process. |
| Its results are included in the image. | Its command is configured as the container's default startup command. |
| Can appear multiple times. | Only the last CMD instruction takes effect. |

Example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN pip install flask

CMD ["python", "app.py"]
```

- `RUN pip install flask` installs Flask during image building.
- `CMD ["python", "app.py"]` starts the application when the container runs.

## 7. Important Points to Remember

1. `RUN` executes commands during image building.
2. It is commonly used to install packages and application dependencies.
3. Each `RUN` instruction can create an image layer.
4. Multiple commands can be combined using `&&`.
5. The results of successful RUN commands become part of the resulting image.
6. `RUN` is different from `CMD` and `ENTRYPOINT`.
7. RUN commands are not automatically executed again every time a container starts.

## 8. Interview Questions

**Q1. What is the purpose of RUN in Dockerfile?**

Answer: The `RUN` instruction executes commands during the Docker image build process. It is commonly used to install packages, dependencies, and configure the image.

**Q2. Does RUN execute during container startup?**

Answer: No