
# Weather App

A containerized weather dashboard built with Node.js, Express, and the OpenWeather API.

This project was created to demonstrate core DevOps practices including Git workflows, Docker containerization, Docker Hub integration, and CI/CD automation with GitHub Actions.

## Features

- Retrieve real-time weather data from the OpenWeather API
- Display temperature, humidity, and weather conditions
- User-friendly web interface using EJS templates
- Environment-based configuration with dotenv
- Dockerized application deployment
- Automated Docker image publishing through GitHub Actions

## Tech Stack

- Node.js
- Express.js
- EJS
- OpenWeather API
- Docker
- Docker Hub
- GitHub Actions
- Git

## Project Structure

```text
weather-app/
├── .github/
│   └── workflows/
│       └── docker.yml
├── public/
├── views/
├── app.js
├── Dockerfile
├── .dockerignore
├── package.json
└── package-lock.json
```

## Local Setup

### Clone the repository

```bash
git clone <repository-url>
cd DevOpsProject1
```

### Install dependencies

```bash
npm install
```

### Configure environment variables

Create a `.env` file:

```env
API_KEY=your_openweather_api_key
```
The API_KEY is free to get at : https://home.openweathermap.org/api_keys 

### Start the application

```bash
node app.js
```

The application will be available at:

```text
http://localhost:3000/weather/Bucharest
```

## Docker

### Build the Docker image

```bash
docker build -t weather-app:latest .
```

### Run the container

```bash
docker run -p 3000:3000 --env-file .env weather-app:v1
```

## CI/CD Pipeline

The project uses GitHub Actions to automate the build and delivery process.

Pipeline flow:

```text
Feature Branch
      ↓
Pull Request
      ↓
Merge to Main
      ↓
GitHub Actions
      ↓
Docker Build
      ↓
Docker Push
      ↓
Docker Hub
```
## Security

API credentials are not stored in the source code.

The application uses environment variables and GitHub Secrets to securely manage sensitive information.

Automated steps:

1. Checkout source code
2. Install project dependencies
3. Build Docker image
4. Authenticate with Docker Hub
5. Publish image to Docker Hub

## DevOps Practices Demonstrated

- Feature branch workflow
- Pull Requests
- Docker containerization
- Docker Hub registry integration
- GitHub Actions CI/CD pipeline
- Secrets management using GitHub Secrets
- Environment variable configuration
- Automated image delivery


## Author  ©iulian03-exe

Built as a personal DevOps learning project focused on containerization and CI/CD automation. 
