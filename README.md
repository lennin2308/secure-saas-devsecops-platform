# Secure SaaS DevSecOps Platform

## Overview

This repository demonstrates end-to-end DevSecOps practices for a cloud-native SaaS application.

The project is based on a small ticketing platform called SecureTicket. The application itself is intentionally
simple. The main objective is to demonstrate secure software delivery, CI/CD security automation, Kubernetes
hardening, runtime detection, threat modeling, and incident response.

## Project Goals

 - Build a simple SaaS application usgin Python FastAPI
 - Implement authentication and role-based access control
 - Add automated security checks to the CI/CD pipeline
 - Secure the container build process
 - Deploy the application to Kubernetes
 - Add Kubernetes security controls
 - Add runtine detection using Falco
 - Document the threat model using Stride
 - Create incident response playbooks

## Planned security controls
 
 - SAST with Semgrep
 - Secret scanning with Gitleaks
 - Dependency scanning with Trevy
 - Container image scanning with Trevy
 - Infrastructure as Code scanning
 - Kubernetes RBAC
 - Kubernetes NetworkPolicies
 - Pod Security settings
 - Falco runtime detection
 - Security logging
 - Incident response playbooks

## Repository Structure

secure-saas-devsecops-platform/
|-- app/
|-- infrastructure/
|-- kubernetes/
|-- security/
|-- monitoring/
|-- docs/
|-- .github/workflows/
|-- README.md
|-- ROADMAP.md
|__ SECURITY.md
