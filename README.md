# jenkins-docker-k8s-pipeline
I created a kind cluster with :
kind create cluster --name ci-demo --config kind-cluster.yaml

Flask is a popular micro framework for building web applications. Flask is a robust tool for building APIs due to its simplicity and ease of use. An application programming interface (API) allows developers to access and use the data and services of a web-based application. Therefore, building a REST API in Flask is very simple.

🔹 What is Jenkins?

Jenkins is an automation server mainly used for CI/CD (Continuous Integration / Continuous Delivery).
It connects to your code repo (GitHub, GitLab, Bitbucket, etc.).
Every time you push code, Jenkins can:
Checkout the code
Run tests / linting
Build artifacts (like Docker images)
Deploy to servers, Kubernetes, or cloud

🔹 How Jenkins works (big picture)

Jenkins Server (Controller)
The “brain” — has a web UI where you configure jobs.
Triggers pipelines when code changes or schedules are met.
Agents (Workers)
Where jobs actually run (build, test, deploy).
Can be local Docker containers, VMs, or Kubernetes pods.
Jobs / Pipelines
A Job = a task (e.g., "build Docker image").
A Pipeline = a set of jobs chained together (e.g., checkout → test → build → deploy).
Plugins
Jenkins is super flexible because of plugins: Git, Docker, Kubernetes, Slack, etc.

🔹 Typical Flow (your project case)

Developer pushes code to GitHub.
GitHub notifies Jenkins via a webhook.
Jenkins runs the pipeline (Jenkinsfile in your repo).
Pipeline stages run:
checkout code
run unit tests
build and push Docker image
deploy via Helm to your kind cluster



🔹 The “Pipe” (CI/CD stages)

Source (GitHub)

You push code → Jenkins gets triggered (webhook or polling).

Checkout

Jenkins pulls the latest code from GitHub.

Lint & Test (CI)

Runs Python unit tests with pytest.

Runs linting (flake8, bandit).

Build Docker Image

Jenkins builds a Docker image of your Flask app using your Dockerfile.

Tags it (e.g., flask-api:commit-sha).

Push Image to Registry

Jenkins pushes the image to Docker Hub (or AWS ECR if you prefer).

Security Scan

Runs Trivy to scan the Docker image for vulnerabilities.

Deploy (CD)

If the branch is main:

Jenkins runs Helm to deploy/update your app on Kubernetes (kind cluster).

Ensures new Pods come up healthy.

Notification

Jenkins can notify (Slack/email) if build/deploy succeeded or failed.

🔹 In short

Jenkins will pipe your code → tests → container → Kubernetes deployment 🚀

That’s why this project looks professional:

It shows recruiters you understand CI/CD best practices.

You’re not just “installing Jenkins” — you’re building a real pipeline that automates software delivery.


jsonify() is a built-in Flask function that converts Python dictionaries and objects into JSON response objects. It also automatically sets:
The correct Content-Type header (application/json)
Proper HTTP status codes (default: 200 OK)
This makes jsonify() more convenient than manually using json.dumps() with Response.

