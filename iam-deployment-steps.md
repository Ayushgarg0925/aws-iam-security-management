# AWS IAM & Security Project Deployment Steps

## Step 1: Create IAM User

* Open AWS Console
* Navigate to IAM
* Click Users
* Select Create User

User Name:

```text
DevOpsUser
```

Click Create User.

---

## Step 2: Create IAM Group

* Navigate to IAM User Groups
* Click Create Group

Group Name:

```text
DevOpsTeam
```

Click Create Group.

---

## Step 3: Add User to Group

* Open DevOpsUser
* Select Add User to Group
* Choose DevOpsTeam

Save Changes.

---

## Step 4: Attach Policies

Open DevOpsTeam Group.

Attach the following AWS Managed Policies:

```text
AmazonEC2ReadOnlyAccess
AmazonS3ReadOnlyAccess
```

Verify both policies are attached successfully.

---

## Step 5: Explore Password Policy

Navigate to:

```text
IAM → Account Settings
```

Review:

* Minimum Password Length
* Password Complexity Requirements
* Password Expiration Settings

---

## Step 6: Explore MFA Settings

Navigate to:

```text
IAM → Users → DevOpsUser → Security Credentials
```

Review:

* MFA Configuration
* MFA Device Assignment Options

---

## Step 7: Explore IAM Roles

Navigate to:

```text
IAM → Roles
```

Review:

* Existing Roles
* Trusted Entities
* Attached Permissions

Examples:

* EC2 Roles
* Lambda Roles
* Service Linked Roles

---

## Validation

Verify the following:

✅ IAM User Created

```text
DevOpsUser
```

✅ IAM Group Created

```text
DevOpsTeam
```

✅ Policies Attached

```text
AmazonEC2ReadOnlyAccess
AmazonS3ReadOnlyAccess
```

✅ Password Policy Reviewed

✅ MFA Settings Reviewed

✅ Roles Section Explored

---

## Result

Successfully implemented AWS IAM security fundamentals including user management, group-based access control, policy assignment, MFA concepts, password policies, and IAM roles.
