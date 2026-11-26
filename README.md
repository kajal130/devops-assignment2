# DevOps Assignment 2 – Docker and GitHub Actions

## 1. Project Overview

This project demonstrates the containerization of a Python Flask application using Docker and automated Docker image builds using GitHub Actions.

## 2. Technologies Used

- Python 3.12
- Flask
- Docker
- GitHub Actions
- Git
- macOS

## 3. Project Structure

```text
devops-assignment2/
├── app.py
├── requirements.txt
├── Dockerfile
├── README.md
└── .github/
    └── workflows/
        └── build.yml
```

## 4. Application Endpoints

| Endpoint | Response |
|---|---|
| / | Hello from DevOps! |
| /health | {"status":"ok"} |

## 5. Build the Docker Image

Run the following command from the project directory:

```bash
docker build -t myapp .
```

The Docker image was successfully built in 52.2 seconds during local testing.

## 6. Run the Docker Container

```bash
docker run -d --name flask-container -p 127.0.0.1:5000:5000 myapp
```

Verify the running container:

```bash
docker ps
```

Open the application in a browser:

```text
http://127.0.0.1:5000/
```

Output:

```text
Hello from DevOps!
```

## 7. Health Check

Run:

```bash
curl -4 localhost:5000/health
```

Actual output:

```json
{"status":"ok"}
```

HTTP Status: 200 OK

### macOS Port Conflict

During testing, the normal localhost request returned HTTP 403 Forbidden from Apple's AirTunes service. However, the application worked correctly using IPv4.

The issue was worked around using:

```bash
curl -4 localhost:5000/health
```

Alternatively:

```bash
curl http://127.0.0.1:5000/health
```

## 8. Docker Container Logs

```bash
docker logs flask-container
```

The container logs confirmed successful HTTP 200 responses for both the home page and health endpoint.

## 9. GitHub Actions CI Workflow

The workflow is located at:

```text
.github/workflows/build.yml
```

The workflow is configured to automatically:

- Trigger on every push.
- Start an Ubuntu runner.
- Check out the repository.
- Build the Docker image.

The GitHub Actions workflow executed successfully in 17 seconds after pushing the project to GitHub.

## 10. Bug Identification and Fixes

### Bug 1: Invalid Docker Instruction

Incorrect:

```dockerfile
FORM python:3.12-slim
```

Correct:

```dockerfile
FROM python:3.12-slim
```

Explanation: FROM is the valid Docker instruction used to specify the base image.

### Bug 2: Incorrect Requirements Filename

Incorrect:

```dockerfile
RUN pip install -r requirement.txt
```

Correct:

```dockerfile
RUN pip install -r requirements.txt
```

Explanation: The original filename was incorrect. The actual dependency file is requirements.txt.

### Bug 3: Incorrect Port Mapping

Incorrect:

```bash
docker run -p 5000:8080 myapp
```

Correct:

```bash
docker run -p 5000:5000 myapp
```

Explanation: The Flask application listens on port 5000 inside the container, not port 8080.

For local testing, the port was bound to 127.0.0.1.

## 11. Stop the Container

```bash
docker stop flask-container
```

To start the existing container again:

```bash
docker start flask-container
```

## 12. Conclusion

The Flask application was successfully containerized, built, executed and tested locally using Docker. All three bugs in the original configuration were identified and corrected. A GitHub Actions workflow was also created to automate Docker image builds on every push.
