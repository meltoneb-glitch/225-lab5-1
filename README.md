# Lab 5.1 CI/CD Pipeline

## Project Overview

This project demonstrates a complete Continuous Integration and Continuous Deployment (CI/CD) pipeline.

The repository is stored in GitHub and automatically processed by Jenkins. Jenkins performs static code analysis, builds a Docker image, pushes the image to DockerHub, deploys the application to Kubernetes, and verifies the deployment.

## Pipeline Stages

1. Source Code Checkout
2. Static Code Analysis
3. Docker Image Build
4. Docker Image Push
5. Kubernetes Deployment
6. Cluster Verification

## Technologies Used

- GitHub
- Jenkins
- Docker
- DockerHub
- Kubernetes
- NGINX

## Purpose

The purpose of this project is to demonstrate modern DevOps practices and show how CI/CD pipelines automate software delivery while improving reliability, consistency, and deployment speed.
