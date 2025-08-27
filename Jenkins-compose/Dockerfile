FROM jenkins/jenkins:lts

USER root

# Tools for adding repos and downloading binaries
RUN apt-get update && apt-get install -y \
    ca-certificates curl gnupg \
 && rm -rf /var/lib/apt/lists/*

# Docker CLI from Docker's official apt repo
RUN install -m 0755 -d /etc/apt/keyrings \
 && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
 && chmod a+r /etc/apt/keyrings/docker.gpg \
 && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
 https://download.docker.com/linux/debian $(. /etc/os-release; echo $VERSION_CODENAME) stable" \
 | tee /etc/apt/sources.list.d/docker.list > /dev/null \
 && apt-get update && apt-get install -y docker-ce-cli \
 && rm -rf /var/lib/apt/lists/*

# Install kubectl (latest stable)
RUN curl -fsSLo /usr/local/bin/kubectl \
     "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl" \
 && chmod +x /usr/local/bin/kubectl

USER jenkins

