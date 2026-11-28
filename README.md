# Exercise 3.1 – Automated Deployment Pipeline

## Project Overview

This project demonstrates a CI/CD deployment pipeline for a Node.js/Express application using Docker, GitHub Actions, Docker Hub, and Watchtower.

## Technologies Used

- Node.js and Express
- Docker and Docker Compose
- GitHub Actions
- Docker Hub
- Watchtower

## Deployment Pipeline

The automated deployment process works as follows:

1. The developer modifies the Express application.
2. Changes are committed and pushed to GitHub.
3. GitHub Actions automatically builds a Docker image.
4. The image is pushed to Docker Hub.
5. Watchtower checks Docker Hub for updated images.
6. Watchtower automatically updates the running application container.

## Docker Image

Docker Hub repository:

`thanuja003/part3-express:latest`

## GitHub Actions

The workflow configuration is located at:

`.github/workflows/release.yml`

The workflow builds and pushes the Docker image whenever code is pushed to the `main` branch.

Docker Hub credentials are stored securely as GitHub Actions repository secrets.

## Running the Application

Start the application and Watchtower:

`docker compose up -d`

Check container status:

`docker compose ps`

Access the application:

http://localhost:3001

Check Watchtower logs:

`docker compose logs watchtower`

## Automatic Deployment Test

The application response was changed to:

**Docker CI/CD Pipeline Version 2!**

After committing and pushing the modification to GitHub:

- GitHub Actions successfully built the updated image.
- The updated image was pushed to Docker Hub.
- Watchtower detected the image update.
- The running application was automatically updated.
- The updated message appeared in the browser.

This verified that the deployment pipeline works without manually rebuilding or restarting the application.

## Security Note

Watchtower has access to the Docker socket. This setup is intended for local educational use rather than a production deployment.