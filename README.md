# AWS IAM & Security Management

## Architecture

```text
AWS Account
      │
      ▼
 IAM Group
(DevOpsTeam)
      │
      ▼
 IAM User
(DevOpsUser)
      │
      ▼
 Attached Policies
 ├─ AmazonEC2ReadOnlyAccess
 └─ AmazonS3ReadOnlyAccess
      │
      ▼
 Security Controls
 ├─ Password Policy
 ├─ MFA
 └─ IAM Roles
```

## Project Overview

This project demonstrates the implementation of AWS Identity and Access Management (IAM) services to manage users, groups, permissions, and security controls.

The objective was to create IAM users and groups, attach AWS managed policies, explore password policies, review MFA settings, and understand IAM roles used for secure access management.

## Technologies Used

* AWS IAM
* AWS Security
* IAM Users
* IAM Groups
* IAM Policies
* MFA
* IAM Roles

## Tasks Performed

1. Created IAM User (DevOpsUser)
2. Created IAM Group (DevOpsTeam)
3. Added User to Group
4. Attached AmazonEC2ReadOnlyAccess Policy
5. Attached AmazonS3ReadOnlyAccess Policy
6. Explored Password Policy Settings
7. Reviewed MFA Configuration
8. Explored IAM Roles and Trusted Entities

## Policies Attached

* AmazonEC2ReadOnlyAccess
* AmazonS3ReadOnlyAccess

## Learning Outcomes

* IAM User Management
* IAM Group Management
* AWS Managed Policies
* Access Control Concepts
* Password Policies
* Multi-Factor Authentication (MFA)
* IAM Roles and Trusted Entities
* AWS Security Best Practices

## Project Structure

```text
aws-iam-security-management/

├── README.md
├── iam-deployment-steps.md
└── screenshots/
```

## Author

Ayush Garg

AWS Cloud & DevOps Engineer (Aspiring)
