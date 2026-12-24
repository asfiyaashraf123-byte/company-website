
# Company Landing Page

## Project Overview

Company Landing Page is a responsive corporate website
built using HTML5 and CSS3.

The application is containerized using Docker and
automatically deployed using Jenkins CI/CD.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub

## Project Structure

company-website/
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md

## Website Features

- Responsive navigation bar
- Hero section
- About Us section
- Three service cards
- Why Choose Us section
- Contact section
- Professional footer
- Desktop, tablet and mobile support
- CSS hover effects

## Docker

The Dockerfile uses the official Nginx Alpine image.

The HTML and CSS files are copied into the Nginx
web root directory:

/usr/share/nginx/html/

Container port 80 is exposed.

### Build Locally

docker build -t company-website:v1 .

### Run Locally

docker run -d --name company-website -p 9090:80 company-website:v1

### Access Application

http://SERVER_IP:9090

## Jenkins Architecture

Two separate Jenkins agents are required.

### Build Agent

Label: build-server

Responsibilities:

- Clone GitHub repository
- Build Docker image
- Authenticate to Docker Hub
- Push Docker image

### Deployment Agent

Label: deploy-server

Responsibilities:

- Pull Docker image from Docker Hub
- Stop and remove the previous container
- Start the new container
- Verify application availability

## Jenkins Requirements

- Jenkins controller
- Two connected Jenkins agents
- Git installed on build agent
- Docker installed on both agents
- curl installed on deployment agent
- Docker permissions for Jenkins agent users
- Git and Credentials Binding plugins
- Pipeline plugin

## Jenkins Credentials

Create a Username with password credential.

ID: dockerhub-credentials

Username: Docker Hub username

Password: Docker Hub access token

Do not store credentials in the repository.

## Configuration

Replace the following placeholders in Jenkinsfile:

DOCKERHUB_USERNAME
DOCKERHUB_REPOSITORY
DOCKERHUB_CREDENTIAL_ID
GITHUB_REPOSITORY_URL

## Deployment Process

1. Push project files to GitHub.
2. Run the Jenkins pipeline.
3. Jenkins checks out the source code on build-server.
4. Docker image is built and pushed to Docker Hub.
5. Deployment stages run on deploy-server.
6. The new Docker image is pulled.
7. The previous container is stopped and removed.
8. A new container is started.
9. HTTP deployment verification is performed.

## Port Mapping

Host Port: 9090

Container Port: 80

## Application URL

http://DEPLOY_SERVER_IP:9090

## Security

Use Jenkins Credentials for Docker Hub authentication.
Never commit passwords, tokens or private keys.
Restrict access to the deployment port as appropriate.

## Notes

The Jenkins controller does not build Docker images.
The build server does not run the deployed application.
Deployment does not use SSH commands.
