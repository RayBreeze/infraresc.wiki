# Getting Started

This guide walks you through installing InfraResc, authenticating with AWS, discovering your infrastructure, and creating your first encrypted infrastructure snapshot.

## Prerequisites

Before using InfraResc, make sure you have:

* Windows 10 or Windows 11
* An AWS account
* AWS CLI v2
* An AWS identity with permission to discover the required AWS resources
* A removable storage device if you want to use physical-media backup

InfraResc currently targets Windows and uses the AWS CLI for browser-based authentication.

---

# 1. Install InfraResc

Download the latest release from the repository's **Releases** page.

The Windows installer checks for AWS CLI v2 and installs it if it is not already available.

After installation, open PowerShell and verify that InfraResc is available:

```powershell
infraresc --help
```

You should see the InfraResc command-line interface and its available commands.

---

# 2. Authenticate with AWS

InfraResc uses AWS browser-based authentication through AWS CLI.

Start authentication with:

```powershell
infraresc auth login
```

InfraResc will start the AWS browser login flow.

You can also specify an AWS profile:

```powershell
infraresc auth login --profile meow
```

The authentication flow opens a browser where you complete AWS authentication.

After authentication, InfraResc verifies the resulting AWS identity.

---

# 3. Check Authentication Status

Verify that InfraResc can access your AWS account:

```powershell
infraresc auth status
```

A successful authentication should display information similar to:

```text
AWS Authentication

Status:      Authenticated
Provider:    AWS
Method:      AWS Sign-In
Account:     123456789012
Principal:   arn:aws:iam::123456789012:...
Region:      us-east-1
Profile:     infraresc
```

The exact account, principal, region, and profile depend on your AWS configuration.

If authentication fails, see [[Authentication](https://chatgpt.com/c/Authentication)](Authentication) and [[Troubleshooting](https://chatgpt.com/c/Troubleshooting)](Troubleshooting).

---

# 4. Configure Your AWS Region

InfraResc operates against a specific AWS region.

Make sure the selected AWS profile has the intended region configured.

You can inspect your AWS configuration with:

```powershell
aws configure list --profile infraresc
```

Replace `infraresc` with your profile name if you are using another profile.

You can also specify a profile when invoking InfraResc commands that support it.

> Always verify the AWS account and region before performing snapshot or recovery operations.

---

# 5. Discover Your Infrastructure

Once authenticated, run an infrastructure scan:

```powershell
infraresc scan
```

You can specify a profile when required:

```powershell
infraresc scan --profile meow
```

The scan discovers AWS resources and relationships.

Conceptually, the process is:

```text
AWS Account
     │
     ▼
Resource Discovery
     │
     ▼
Resource Relationships
     │
     ▼
Dependency Graph
     │
     ▼
Infrastructure State
```

InfraResc uses AWS Resource Explorer for resource discovery and service-specific AWS APIs to discover relationships that are not directly exposed by Resource Explorer.

---

# 6. Understand the Scan

A discovered infrastructure resource has a canonical identity based on its AWS ARN.

For example:

```text
arn:aws:ec2:us-east-1:123456789012:instance/i-0123456789abcdef
```

Relationships between resources are then represented as graph edges.

For example:

```text
EC2 Instance
     │
     ├── IN_SUBNET ───────────► Subnet
     │                            │
     │                            └── BELONGS_TO_VPC ──► VPC
     │
     ├── USES_SECURITY_GROUP ──► Security Group
     │
     └── ATTACHED_VOLUME ──────► EBS Volume
```

This dependency information is important later during recovery.

---

# 7. Create an Infrastructure Snapshot

After confirming that the discovered infrastructure is correct, create a snapshot:

```powershell
infraresc snapshot
```

InfraResc captures the current infrastructure state, including:

* AWS account
* AWS region
* resources
* resource relationships
* dependency graph
* supported resource configuration
* snapshot metadata
* collection warnings

The resulting artifact uses the `.irs` extension.

For example:

```text
infraresc-2026-09-19.irs
```

The exact filename depends on the snapshot operation.

---

# 8. Protect the Snapshot

InfraResc encrypts infrastructure snapshots using a password-based encryption scheme.

The cryptographic pipeline is:

```text
Snapshot
   │
   ▼
Argon2id
   │
   ▼
256-bit encryption key
   │
   ▼
AES-256-GCM
   │
   ▼
Encrypted .irs artifact
```

When creating or opening a protected snapshot, InfraResc requires the encryption password.

**Keep this password safe.**

If the password is lost, the encrypted snapshot cannot be used for recovery.

---

# 9. Store the Snapshot on Physical Media

InfraResc can store `.irs` snapshots on removable storage.

Start the media workflow with:

```powershell
infraresc media
```

The media subsystem can:

* detect external media
* prepare InfraResc media
* store snapshots
* list stored snapshots
* inspect snapshot metadata
* verify snapshot integrity

To store a snapshot:

```powershell
infraresc media store
```

InfraResc records metadata about the stored artifact, including its SHA-256 checksum.

---

# 10. Verify the Backup

After storing a snapshot, verify its integrity:

```powershell
infraresc media verify
```

InfraResc calculates the SHA-256 digest of the stored artifact and compares it with the checksum recorded in the media manifest.

A successful verification looks conceptually like:

```text
Manifest SHA-256:
<hash>

Actual SHA-256:
<hash>

Integrity: OK
```

If the values differ, the stored artifact should not be treated as a trusted recovery artifact.

---

# 11. Inspect Stored Snapshots

List snapshots available on InfraResc-managed media:

```powershell
infraresc media list
```

Inspect a particular snapshot:

```powershell
infraresc media inspect
```

This allows you to review information such as:

* snapshot identifier
* filename
* size
* SHA-256 checksum
* storage timestamp
* media location

---

# 12. Detect Infrastructure Changes

A snapshot represents the infrastructure at a particular point in time.

If the live AWS environment changes later, InfraResc can compare the snapshot against the current environment.

Run:

```powershell
infraresc diff
```

The comparison can identify resources that are:

```text
Snapshot
   │
   ├── Missing
   │      └── Exists in snapshot, absent from AWS
   │
   ├── Changed
   │      └── Exists, but configuration differs
   │
   └── Unchanged
          └── Matches the snapshot
```

This is the basis for selective recovery.

---

# 13. Recover Infrastructure

When recovery is required:

```powershell
infraresc recover
```

InfraResc will:

1. Select a snapshot from InfraResc-managed media.
2. Request the snapshot encryption password.
3. Authenticate and decrypt the snapshot.
4. Validate the snapshot.
5. Connect to the live AWS account.
6. Verify that the snapshot account matches the live account.
7. Verify that the snapshot region matches the live region.
8. Discover the current infrastructure.
9. Determine missing and changed resources.
10. Resolve dependency order.
11. Recover resources that require recovery.
12. Rediscover the infrastructure.
13. Perform post-recovery verification.

The high-level recovery flow is:

```text
Encrypted Snapshot
       │
       ▼
   Decryption
       │
       ▼
 Snapshot Validation
       │
       ▼
 Live AWS Discovery
       │
       ▼
      Diff
       │
       ▼
Missing / Changed
       │
       ▼
Dependency Resolution
       │
       ▼
    Recovery
       │
       ▼
Post-Recovery Discovery
       │
       ▼
   Verification
```

---

# 14. Safety Checks

InfraResc performs account and region validation before recovery.

The snapshot contains the AWS account and region from which it was created.

Before recovery begins, these values are compared against the currently authenticated AWS environment.

For example:

```text
Snapshot Account: 123456789012
Live Account:     987654321098
```

This mismatch causes recovery to stop instead of attempting to restore infrastructure into an unintended account.

The same check is performed for the AWS region.

---

# 15. Your First Complete Workflow

For a first-time test environment, the recommended workflow is:

```powershell
# Authenticate
infraresc auth login

# Verify identity
infraresc auth status

# Discover infrastructure
infraresc scan

# Create snapshot
infraresc snapshot

# Store snapshot on removable media
infraresc media store

# Verify stored artifact
infraresc media verify

# Later: compare live infrastructure
infraresc diff

# Recover missing / changed resources
infraresc recover
```

For testing recovery, use a dedicated AWS account or isolated test environment rather than production infrastructure.

---
