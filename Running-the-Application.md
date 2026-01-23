# Project Structure

The repository is organized as follows:

- **API-gateway/** – API Gateway service (Dockerized)
- **Backend/** – Backend service (Dockerized)
- **Frontend/** – Frontend service (Dockerized)
- **Architecture/** – Contains `compose.yaml` and project documentation
- **.env** – Environment configuration file
- **compose.yaml** – Docker Compose file to orchestrate services

Each service is a separate repo/docker subproject, managed together via Docker Compose.