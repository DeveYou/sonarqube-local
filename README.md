# SonarQube Local Setup

This project provides a simple Docker Compose configuration to run [SonarQube](https://www.sonarqube.org/) locally. The main goal is to facilitate local code analysis and quality management.

## Prerequisites

- [Docker](https://www.docker.com/) installed
- [Docker Compose](https://docs.docker.com/compose/) installed

## Quick Start

1. Clone this repository (if not already done).
2. Start the SonarQube service:

   ```bash
   docker-compose up -d
   ```

3. Access the SonarQube dashboard at [http://localhost:9000](http://localhost:9000).
   - **Default Credentials**:
     - Username: `admin`
     - Password: `admin`

## Configuration

The setup uses the `sonarqube:latest` image and creates the following persistent volumes to ensure data is retained across restarts:

- `sonarqube_data`: Stores database and data files.
- `sonarqube_logs`: Stores SonarQube logs.
- `sonarqube_extensions`: Stores plugins and extensions.

## Stopping the Service

To stop the SonarQube container:

```bash
docker-compose down
```
