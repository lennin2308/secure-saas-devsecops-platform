# Architecture

## High-Level Architecture

Developer
|
v
Github repository
|
v
Github Actions CI/CD
|
+--> Unit Tests
+--> SAST
+--> Secret Scanning
+--> Dependency Sacnning
+--> Container Scanning
+--> IaC scanning
|
v
Container Registry
|
v
Kubernetes Cluster
+--> SecureTicket API
+--> Application Database
+--> monitoring
+--> Falco Runtime Detection
