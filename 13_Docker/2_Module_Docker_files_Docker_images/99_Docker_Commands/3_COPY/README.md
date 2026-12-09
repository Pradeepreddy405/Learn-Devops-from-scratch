# Dockerfile – COPY Instruction

## 1. What is the COPY Instruction?

The `COPY` instruction copies files and directories from the build context (your local project directory) into the Docker image.

In simple words:

`COPY` tells Docker which files or directories need to be copied from your local machine into the container's filesystem during the image build.

## 2. Syntax

```dockerfile
COPY <source> <destination>
```

### Examples

```dockerfile
COPY app.py /app/
```

```dockerfile
COPY requirements.txt /app/
```

```dockerfile
COPY . .
```

### Understanding the Syntax

- `COPY` – Dockerfile instruction.
- `source` – File or directory from the build context.
- `destination` – Location inside the Docker image where the files should be copied.

## 3. Why Do We Need COPY?

Imagine you have developed a Python application on your local machine.

Your project contains:

- `app.py` – Application source code.
- `requirements.txt` – Python dependencies.
- `templates/` – HTML templates.
- `static/` – CSS, JavaScript and image files.

Now, you want to run this application inside a Docker container.

The Docker image does not automatically contain your local application files.

You need to copy those files into the image using the `COPY` instruction.

For example:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .
```

Here:

- `FROM` selects the Python base image.
- `WORKDIR` sets `/app` as the working directory.
- `COPY . .` copies the contents of the build context into `/app`.

## 4. How Does COPY Work?

Consider the following project structure:

```text
PYTHON-APPLICATION/
│
├── Dockerfile
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    └── style.css
```

Dockerfile:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY . .

CMD ["python", "app.py"]
```

Let's understand the execution step by step.

| Step | Instruction | Purpose |
|---|---|---|
| 1 | `FROM python:3.12-slim` | Selects the Python base image. |
| 2 | `WORKDIR /app` | Sets `/app` as the working directory. |
| 3 | `COPY . .` | Copies project files into `/app`. |
| 4 | `CMD ["python", "app.py"]` | Defines the application startup command. |

After the COPY instruction, the container image will contain:

```text
/app/
│
├── app.py
├── requirements.txt
├── templates/
│   └── index.html
└── static/
    └── style.css
```

## 5. Understanding COPY . .

Consider:

```dockerfile
COPY . .
```

The first dot (`.`) represents the current build context.

The second dot (`.`) represents the current working directory inside the image.

For example:

```dockerfile
WORKDIR /app

COPY . .
```

This means:

- Source (`.`): Copy files from the build context.
- Destination (`.`): Copy them into `/app`.

**Important:** `COPY` copies files from the build context, not from arbitrary locations on your host machine. Files excluded through `.dockerignore` are not included.

## 6. Difference Between COPY and ADD

Both `COPY` and `ADD` can copy files into an image.

However, they have different capabilities.

| COPY | ADD |
|---|---|
| Copies files and directories. | Copies files and directories. |
| Does not automatically extract local archives. | Can automatically extract supported local tar archives. |
| Preferred for ordinary file copying. | Useful when its additional functionality is required. |

Example:

```dockerfile
COPY app.py /app/
```

```dockerfile
ADD application.tar.gz /app/
```

**Best practice:** Prefer `COPY` for normal file and directory copying. Use `ADD` when you specifically need its additional features.

## 7. Important Points to Remember

1. `COPY` copies files from the build context into the image.
2. It supports copying individual files and directories.
3. `COPY . .` copies the build context contents into the current working directory.
4. The destination directory is created if necessary.
5. `.dockerignore` can exclude unnecessary files from the build context.
6. `COPY` does not install application dependencies.
7. Files copied using `COPY` become part of the resulting image filesystem.

## 8. Interview Questions

**Q1. What is the purpose of COPY in Dockerfile?**

Answer: The `COPY` instruction copies files and directories from the build context into the Docker image.

**Q2. What does COPY . . mean?**

Answer: It copies the contents of the current build context into the current working directory inside the image.

**Q3. What is the difference between COPY and ADD?**

Answer: Both copy files, but `ADD` also supports additional functionality such as automatically extracting local tar archives. `COPY` is preferred for ordinary file copying.

**Q4. Can COPY copy files from outside the build context?**

Answer: No. The source files must be available within the build context and must not be excluded by `.dockerignore`.

**Q5. Does COPY install application dependencies?**

Answer: No. `COPY` only copies files. Instructions such as `RUN npm install` or `RUN pip install` are used to install dependencies.

## 9. Hands-on Exercise

### Step 1: Create a Project Directory

```bash
mkdir copy-demo
cd copy-demo
```

### Step 2: Create an Application File

```bash
echo "Hello from Docker COPY instruction" > app.txt
```

### Step 3: Create a Dockerfile

```dockerfile
FROM ubuntu:24.04

WORKDIR /app

COPY app.txt /app/

CMD ["cat", "/app/app.txt"]
```

### Step 4: Build the Docker Image

```bash
docker build -t copy-demo:v1 .
```

### Step 5: Run the Container

```bash
docker run --name copy-container copy-demo:v1
```

Expected output:

```text
Hello from Docker COPY instruction
```

### Expected Learning Outcome

After completing this exercise, you should understand:

- How Docker copies local files into an image.
- How source and destination paths work.
- How `COPY . .` works with `WORKDIR`.
- How application files become available inside a container.

## 10. Key Takeaway

**COPY = Copy Files from Build Context into Docker Image**

The `COPY` instruction allows us to transfer application source code, configuration files, dependencies manifests, and other required files into the Docker image.