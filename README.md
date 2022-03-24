# .NET Microservices Cloud Native eCommerce Platform

A sample cloud-native eCommerce application built using a **microservices architecture with .NET Core, Docker, and Kubernetes**.

Repository: https://github.com/keithevans1019/dotnet-microservices-cloud-native-ecommerce

Author: Keith Evans  
GitHub Username: keithevans1019

---

## Overview

This project demonstrates how to build and deploy a **cloud-native eCommerce platform** using a modern microservices architecture.

The application is designed to run inside containers using Docker and can be orchestrated using container orchestration platforms such as Kubernetes, Docker Swarm, or Service Fabric.

It provides a practical example of how enterprise systems can be built using scalable, distributed services that communicate with each other through asynchronous messaging and APIs.

---

## Architecture

The application follows a **microservices-based architecture**, where each service is independently deployable and responsible for a specific business capability.

Each microservice can be developed, deployed, and scaled independently, making the system more resilient and flexible.

Key characteristics of the architecture include:

- Independent microservices
- Containerized services using Docker
- Container orchestration using Kubernetes or Docker Swarm
- Distributed configuration management
- Secure secret storage
- Scalable and cloud-ready infrastructure

---

## Key Technologies

### Backend Technologies

- .NET Core
- ASP.NET Core Web API
- Microservices Architecture
- RESTful APIs
- RabbitMQ for messaging
- SQL Server database
- Redis caching

### Cloud & Infrastructure

- Docker containerization
- Kubernetes orchestration
- Docker Swarm support
- Azure Service Fabric support
- Azure App Configuration
- Azure Key Vault for secure configuration
- Cloud-ready deployment architecture

---

## What does it do?
The sample backend is composed of 7 microservices, 5 of which are used to achieve one simple scenario. They implement single workflow, user submits his purchase in an online store. Consider below architecture diagram:
![Blah](https://github.com/pwlodek/ECommerce.Microservices/blob/master/Presentation/Architecture.png)

## Microservices Features

The system demonstrates how microservices communicate and operate in a distributed environment.

Key capabilities include:

- Independent service deployment
- Service-to-service communication
- Message-based communication using RabbitMQ
- Distributed caching using Redis
- Containerized service infrastructure
- Cloud configuration management
- Secure handling of secrets and connection strings

---

## Configuration Options

The application can run in different environments depending on configuration.

### Local Development

The application can be configured to use local resources such as:

- RabbitMQ
- SQL Server
- Redis

All services can run locally using Docker containers.

---

### Cloud Deployment

For cloud-based deployments, the system integrates with:

- Azure App Configuration
- Azure Key Vault

These services allow secure storage of sensitive configuration data such as connection strings, API keys, and environment variables.

---

## Deployment Options

The application supports multiple deployment strategies.

### Docker

Run the entire system locally using Docker containers.

### Docker Swarm

Use Docker Swarm to orchestrate containerized services.

### Kubernetes

Deploy and orchestrate the microservices using Kubernetes for production-grade scalability.

### Azure Service Fabric

The application can also run using Azure Service Fabric for distributed service orchestration.

---

## Benefits of This Architecture

This project demonstrates several benefits of a cloud-native microservices architecture:

- Independent scaling of services
- Improved fault isolation
- Easier deployment pipelines
- Flexible cloud deployment options
- Secure configuration management
- High system resilience

---

## Learning Objectives

Developers studying this project will gain insights into:

- Building microservices with .NET Core
- Containerizing applications with Docker
- Orchestrating containers with Kubernetes
- Managing configuration in distributed systems
- Implementing messaging between services
- Deploying cloud-native applications

---

## Disclaimer

This project is intended for educational purposes to demonstrate modern cloud-native application development practices using microservices architecture.

---

## Author

Keith Evans  
GitHub Username: keithevans1019