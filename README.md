# AWS CodePipeline + CodeBuild + S3 Static Website Deployment

## Project Overview

This project demonstrates a complete CI/CD pipeline for deploying a static website using:

* GitHub
* GitHub Webhook
* AWS CodePipeline
* AWS CodeBuild
* Amazon S3
* S3 Static Website Hosting

Whenever code is pushed to GitHub, CodePipeline automatically starts.

The pipeline:

1. Downloads source code from GitHub.
2. Passes source code to CodeBuild.
3. CodeBuild packages website files into a Build Artifact.
4. CodePipeline Deploy Stage deploys the artifact to S3.
5. S3 Static Website Hosting serves the website.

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
    └── Deploy Stage (S3)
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

# BuildSpec Explained

## Install Phase

```yaml
install:
  commands:
```

Purpose:

```text
Prepare build environment.
```

For this project:

```text
No Java Compilation
No Maven Build
No Gradle Build
No Spring Boot Packaging
No NodeJS Build
```

---

## Build Phase

```yaml
build:
  commands:
```

Purpose:

```text
Validate and prepare static website files.
```

---

## Artifacts Section

```yaml
artifacts:
  files:
    - '**/*'
  base-directory: 'src/main/webapp'
```

Meaning:

```text
Take all files from:

src/main/webapp

and package them into BuildArtifact.
```

Examples:

```text
index.html
css/style.css
js/app.js
images/logo.png
```

---

# CI/CD Flow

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
Static Website Hosting
    │
    ▼
Browser
```

---

# Source Stage

Purpose:

```text
Download source code from GitHub.
```

Output:

```text
SourceArtifact
```

Contains:

```text
Entire GitHub Repository
```

---

# Build Stage

Purpose:

```text
Execute buildspec.yml
Create BuildArtifact
```

Input:

```text
SourceArtifact
```

Output:

```text
BuildArtifact
```

CodeBuild will:

```text
1. Receive SourceArtifact from CodePipeline.

2. Execute Install Phase.

3. Execute Build Phase.

4. Collect website files from:

   src/main/webapp

5. Package files into:

   BuildArtifact

6. Return BuildArtifact to CodePipeline.
```

CodeBuild DOES NOT deploy to S3.

---

# Deploy Stage

Purpose:

```text
Deploy BuildArtifact to S3.
```

Input:

```text
BuildArtifact
```

Configuration:

```text
Bucket:
my-portfolio-webapp-bucket

Extract file before deploy:
Enabled
```

Deploy Stage:

```text
1. Receives BuildArtifact.

2. Extracts files.

3. Uploads files to S3.

4. Replaces previous website version.
```

---

# Artifact Flow

```text
GitHub Repository
        │
        ▼
SourceArtifact
        │
        ▼
AWS CodeBuild
        │
        ▼
BuildArtifact
        │
        ▼
CodePipeline Deploy Stage
        │
        ▼
Amazon S3 Bucket
```

---

# S3 Website Bucket

Bucket Name:

```text
my-portfolio-webapp-bucket
```

Contents:

```text
index.html
css/style.css
js/app.js
images/logo.png
```

---

# IAM Roles Used

There are two AWS service roles.

```text
CodeBuild Role

CodePipeline Role
```

---

# CodeBuild Role

Example:

```text
codebuild-my-portfolio-service-role
```

Purpose:

```text
Create BuildArtifact

Upload Build Logs

Access Pipeline Artifacts
```

Policy Example:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:GetObject",
    "s3:PutObject"
  ],
  "Resource": "*"
}
```

---

# CodePipeline Role

Example:

```text
AWSCodePipelineServiceRole-ap-south-1-my-portfolio-pipeline
```

Purpose:

```text
Read BuildArtifact

Deploy files to S3
```

Policy Required:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3DeployAccess",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::my-portfolio-webapp-bucket",
        "arn:aws:s3:::my-portfolio-webapp-bucket/*"
      ]
    }
  ]
}
```

---

# Why Did Deploy Fail?

Error:

```text
AccessDenied

CodePipeline was not authorized to perform:

s3:PutObject
```

Reason:

```text
CodePipeline Role lacked S3 permissions.
```

Fix:

```text
Add S3DeployAccess policy
to the CodePipeline Role.
```

---

# Why Two Resources?

## Bucket Resource

```text
arn:aws:s3:::my-portfolio-webapp-bucket
```

Represents:

```text
The Bucket Itself
```

Used For:

```text
s3:ListBucket
```

Example:

```text
List all files in bucket
```

---

## Object Resource

```text
arn:aws:s3:::my-portfolio-webapp-bucket/*
```

Represents:

```text
All files inside bucket
```

Examples:

```text
index.html
css/style.css
js/app.js
images/logo.png
```

Used For:

```text
s3:GetObject
s3:PutObject
s3:DeleteObject
```

---

# S3 Bucket Policy

Purpose:

```text
Allow browsers to access website files.
```

Policy:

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

# Bucket Policy Explained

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
All files inside bucket
```

---

# Why Doesn't Bucket Policy Mention CodePipeline?

Because CodePipeline authenticates using IAM.

```text
CodePipeline
     │
     ▼
IAM Role
     │
     ▼
S3
```

AWS already knows who CodePipeline is.

Bucket Policy is only for:

```text
Public Website Visitors
```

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
Deploy Stage (S3)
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

# Key Learning Outcomes

```text
GitHub Webhooks

AWS CodePipeline

AWS CodeBuild

SourceArtifact

BuildArtifact

S3 Static Website Hosting

IAM Roles

IAM Policies

Bucket Policies

CI/CD Pipeline Design

Source → Build → Deploy Workflow
```

![img.png](img.png)