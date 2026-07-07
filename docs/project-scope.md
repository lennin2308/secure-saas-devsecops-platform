## Project Scope: Secure SaaS DevSecOps Platform

### Project Name
Secureticket

### Objective
The objective of this project is to demonstrate end-to-end DevSecOps practices for a cloud-native SaaS application.

the project focuses on securing the software delivery lifecycle from development to runtime by integrating secure
coding, CI/CD security checks, infrastructure as code scanning, Kubernetes hardening, threat modeling, and 
incident response documentation.

### User Roles

#### User

A standard user can:
 - Crete tickets
 - View their own tickets
 - Update their own tickets

#### Admin

An administrator can:
 - View all tickets
 - Update all tickers
 - Close tickets
 - Manage users

#### Auditor

An auditor can:
 - View tickets
 - Manage users
 - Review security events

An auditor cannot:
 - Modify tickets
 - Manage users
 - Change application configuration

### Core features

The minimun application features are:
 - User authentication
 - JWT-based session handling
 - Role-based access control
 - Ticket creation
 - Ticket update
 - Ticket status management
 - Audit logging
 - Security-relevant event logging

### Security Objectives

The project aims to demonstrate the following security objectives:
 1. Prevent authorized access to tickets
 2. Enforce least privilege through role-based access control
 3. Detect secrets accidentally committed to the repo
 4. Detect vulnerable dependencies before deployment
 5. Detect insecure container images before deployment
 6. Harden kubernetes workloads using secure defaults
 7. Detect suspicious runtime behavior in containers.
 8. Maintain audit logs for security security-relevant actions
 9. Document threats, mitigations, and residual risks.
 10. Provide incident response playbooks for common SaaS security incidents.

### Security Controls Planned

The following controls will be implemented during the projects:

#### Application Security

 - Input validation
 - JWT authetication
 - Role-based access control
 - Secure error handling
 - Structured security logging

#### CI/CD Security

 - Minimal Docker base image
 - Non-root container user
 - Read-only filesystem where possible
 - No unnecessary packages
 - Image vulnerability scanning

#### Kubernetes security

 - Namespace isolation
 - RBAC
 - NetworkPolciies
 - Resource limits
 - Pod security settings
 - Restricted container privileges

#### Runtime security

 - Falco runtime detection
 - Suspicious shell detection
 - Sensitive file access detection
 - Unexpected network connection detection

#### Security Operations

 - Incident response playbooks
 - Threat model
 - Detection documentation
 - Attack scenarios
 - Lessons learned

## Initial Architecture

User
|
v
FastAPI Application
|
v
Application Database
|
v
Audit logs

Developer
|
v
Github repository
|
v
github actions CI/CD
|
+--> Unit tests
+--> SAST
+--> Secret scanning
+--> Dependency scanning
+--> Container scanning
+--> IaC sanning
|
v
Container registry
|
v
Kubernetes runtime
|
+--> Network polciies
+--> RBAC
+--> Pod Security
+--> Falco runtime Detection
|
v
Monitoring and Alerts
