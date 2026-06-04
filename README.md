# AWS CodePipeline + CodeBuild + S3 Static Website Deployment

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for deploying a static website using:

* GitHub Repository
* GitHub Webhook
* AWS CodePipeline
* AWS CodeBuild
* Amazon S3
* S3 Static Website Hosting

Whenever code is pushed to GitHub, AWS CodePipeline is automatically triggered. CodePipeline downloads the source code, invokes AWS CodeBuild to package the website files into a build artifact, and then deploys the artifact to an Amazon S3 bucket configured for Static Website Hosting.

---

# Architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    │ Push Code
    ▼
GitHub Webhook
    │
    ▼
AWS CodePipeline
    │
    ├── Source Stage
    │
    ├── Build Stage (CodeBuild)
    │
    └── Deploy Stage
    ▼
Amazon S3 Bucket
    │
    ▼
Static Website Hosting
    │
    ▼
Browser
```

---

# Repository Structure

```text
aws-cicd-codepipeline-s3-portfolio-app
│
├── buildspec.yml
├── README.md
│
└── src
    └── main
        └── webapp
            ├── index.html
            ├── css
            ├── js
            └── images
```

---

# BuildSpec Configuration

```yaml
version: 0.2

phases:
  install:
    commands:
      - echo "Nothing to install"
      - echo "This project is a static website"

  build:
    commands:
      - echo "Preparing static website files"

artifacts:
  files:
    - '**/*'
  base-directory: 'src/main/webapp'
```

---

# Application Structure

```text
src/main/webapp/
├── index.html
├── css/
├── js/
└── images/
```

---

# CI/CD Flow

```text
Developer
    │
    ▼
GitHub Repository
    │
    │ Push Code
    ▼
GitHub Webhook
    │
    ▼
AWS CodePipeline
    │
    ▼
Source Stage
    │
    ▼
SourceArtifact
    │
    ▼
Build Stage (CodeBuild)
    │
    ▼
BuildArtifact
    │
    ▼
Deploy Stage
    │
    ▼
my-portfolio-webapp-bucket
    │
    ▼
S3 Static Website Hosting
    │
    ▼
Browser
```

---

# What Happens During Pipeline Execution

## Step 1 - Source Stage

CodePipeline downloads source code from GitHub.

Input:

```text
GitHub Repository
```

Output:

```text
SourceArtifact
```

Flow:

```text
GitHub
    │
    ▼
SourceArtifact
```

---

## Step 2 - Build Stage (CodeBuild)

CodeBuild receives SourceArtifact.

CodeBuild executes:

```text
buildspec.yml
```

CodeBuild:

```text
1. Downloads SourceArtifact

2. Executes Install Phase

3. Executes Build Phase

4. Collects files from:

   src/main/webapp

5. Packages website files

6. Creates:

   BuildArtifact

7. Returns BuildArtifact to CodePipeline
```

Flow:

```text
SourceArtifact
      │
      ▼
AWS CodeBuild
      │
      ▼
BuildArtifact
```

---

## Step 3 - Deploy Stage

CodePipeline Deploy Stage receives BuildArtifact.

Deploy Stage:

```text
1. Extracts BuildArtifact

2. Copies files to:

   my-portfolio-webapp-bucket

3. Overwrites previous website files

4. Makes latest version available
```

Flow:

```text
BuildArtifact
      │
      ▼
CodePipeline Deploy Stage
      │
      ▼
my-portfolio-webapp-bucket
```

---

# What Does CodeBuild Actually Do?

CodeBuild does NOT deploy to S3.

CodeBuild only:

```text
Build
Package
Create Artifact
Return Artifact
```

Output:

```text
BuildArtifact
```

Example:

```text
index.html
css/
js/
images/
```

are packaged into:

```text
BuildArtifact
```

and returned to CodePipeline.

---

# What Does CodePipeline Actually Do?

CodePipeline orchestrates the entire workflow.

Responsibilities:

```text
Source Management

Artifact Management

Build Orchestration

Deployment Orchestration
```

Flow:

```text
Source Stage
      │
      ▼
Build Stage
      │
      ▼
Deploy Stage
```

---

# Why Do We Need Artifacts?

Artifacts are packages passed between pipeline stages.

## SourceArtifact

Created by:

```text
Source Stage
```

Contains:

```text
Entire GitHub Repository
```

Used by:

```text
CodeBuild
```

---

## BuildArtifact

Created by:

```text
CodeBuild
```

Contains:

```text
Website Files
```

Examples:

```text
index.html
css/
js/
images/
```

Used by:

```text
Deploy Stage
```

---

# S3 Website Bucket

Bucket Name:

```text
my-portfolio-webapp-bucket
```

Example Contents:

```text
my-portfolio-webapp-bucket
├── index.html
├── css/style.css
├── js/app.js
└── images/logo.png
```

---

# Why Do We Need IAM Permissions?

There are three actors interacting with AWS resources.

---

# Actor 1 - AWS CodePipeline

Responsibilities:

```text
Download Source Code

Pass Artifacts Between Stages

Deploy Files To S3
```

Typical Permissions:

```text
s3:GetObject
s3:PutObject
s3:DeleteObject
```

---

# Actor 2 - AWS CodeBuild

Responsibilities:

```text
Build Project

Create BuildArtifact

Upload Logs
```

Typical Permissions:

```text
logs:CreateLogGroup
logs:CreateLogStream
logs:PutLogEvents

s3:GetObject
s3:PutObject
```

Used for:

```text
CodePipeline Artifact Bucket
```

---

# Actor 3 - Website Visitor

Responsibilities:

```text
Access Website Files
```

Flow:

```text
Browser
    │
    ▼
S3 Static Website
```

Without permission:

```text
403 Access Denied
```

---

# Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-portfolio-webapp-bucket/*"
    }
  ]
}
```

---

# Why Is The Bucket Policy Required?

Website visitors are not authenticated AWS users.

Without the policy:

```text
Browser
    │
    ▼
S3 Bucket
    │
    ▼
403 Access Denied
```

With the policy:

```text
Browser
    │
    ▼
S3 Bucket
    │
    ▼
Website Files Returned
```

---

# Bucket Policy Breakdown

## Principal

```json
"Principal": "*"
```

Meaning:

```text
Anyone on the Internet
```

Examples:

```text
Chrome
Firefox
Safari
Edge
Mobile Browser
```

---

## Action

```json
"Action": "s3:GetObject"
```

Meaning:

```text
Read File
Download File
```

Examples:

```text
index.html
style.css
app.js
logo.png
```

---

## Resource

```json
"Resource": "arn:aws:s3:::my-portfolio-webapp-bucket/*"
```

Meaning:

```text
All files inside the bucket
```

---

# Why Doesn't The Bucket Policy Mention CodeBuild or CodePipeline?

Because AWS services authenticate using IAM Roles.

Flow:

```text
CodePipeline
    │
    ▼
IAM Role
    │
    ▼
S3
```

```text
CodeBuild
    │
    ▼
IAM Role
    │
    ▼
S3
```

AWS already knows who these services are.

Public access is only required for website visitors.

---

# Final Deployment Flow

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
GitHub Webhook
    │
    ▼
AWS CodePipeline
    │
    ▼
Source Stage
    │
    ▼
SourceArtifact
    │
    ▼
Build Stage (CodeBuild)
    │
    ▼
BuildArtifact
    │
    ▼
Deploy Stage
    │
    ▼
my-portfolio-webapp-bucket
    │
    ▼
S3 Static Website Hosting
    │
    ▼
Users Access Website
```

---

# Key Learning Outcomes

```text
GitHub Webhooks

AWS CodePipeline

AWS CodeBuild

BuildSpec Configuration

Artifact Management

IAM Roles

IAM Policies

S3 Bucket Policies

S3 Static Website Hosting

Source → Build → Deploy Workflow

CI/CD Pipeline Design
```
