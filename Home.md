# InfraResc

InfraResc is a command-line disaster recovery and infrastructure backup tool for Amazon Web Services.

It is designed around a simple idea:

> Your cloud infrastructure should be recoverable even when the cloud environment itself is no longer trustworthy.

InfraResc discovers AWS infrastructure, maps relationships between resources, captures configuration into encrypted snapshots, stores those snapshots on portable physical media, verifies their integrity, and can reconstruct missing or changed infrastructure from a snapshot.

## What InfraResc Does

```text
                         AWS Account
                              │
                              ▼
                    ┌───────────────────┐
                    │ Infrastructure    │
                    │ Discovery         │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ Relationship &    │
                    │ Dependency Graph  │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ Configuration     │
                    │ Snapshot          │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ Encryption        │
                    │ + Integrity       │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ Portable Media    │
                    │ (.irs artifact)   │
                    └─────────┬─────────┘
                              │
                    disaster / failure
                              │
                              ▼
                    ┌───────────────────┐
                    │ Live AWS State    │
                    │ Comparison        │
                    └─────────┬─────────┘
                              │
                     missing / changed
                              │
                              ▼
                    ┌───────────────────┐
                    │ Dependency-Aware  │
                    │ Recovery          │
                    └─────────┬─────────┘
                              │
                              ▼
                    ┌───────────────────┐
                    │ Post-Recovery     │
                    │ Verification      │
                    └───────────────────┘
```

## Core Capabilities

### AWS Infrastructure Discovery

InfraResc uses AWS Resource Explorer to discover infrastructure resources and treats their canonical AWS ARNs as the persistent resource identity.

Relationship discovery then queries service-specific AWS APIs to determine how resources are connected.

This allows InfraResc to represent infrastructure as a graph rather than as an unrelated collection of resources.

### Dependency Graph

Relationships discovered from AWS are converted into a dependency graph.

For example:

```text
EC2 Instance
    │
    ├── Subnet
    │     └── VPC
    │
    ├── Security Group
    │     └── VPC
    │
    ├── Network Interface
    │
    └── EBS Volume
```

The graph is topologically resolved so dependencies can be restored before the resources that depend on them.

Cycles are detected during graph resolution rather than silently producing an invalid recovery order.

### Infrastructure Snapshots

A snapshot contains more than resource identifiers.

A snapshot records:

* AWS account
* AWS region
* resources
* resource relationships
* dependency graph
* resource configurations
* snapshot creation time
* warnings generated during collection

The snapshot format is versioned so the artifact can evolve independently of the CLI.

### Encrypted Recovery Artifacts

InfraResc stores infrastructure snapshots as encrypted artifacts.

The cryptographic layer uses:

```text
Password
   │
   ▼
Argon2id
   │
   ▼
256-bit key
   │
   ▼
AES-256-GCM
   │
   ▼
Encrypted snapshot
```

Artifacts contain the information required to reconstruct the key-derivation parameters and identify the encryption format.

Authentication failures and modified ciphertext are rejected rather than producing unverified plaintext.

### Physical Media

InfraResc is designed to work with removable physical storage.

Snapshots can be copied to InfraResc-managed media and recorded in a media manifest.

Each stored snapshot has:

* filename
* size
* SHA-256 digest
* storage timestamp
* generated snapshot identifier

The integrity of a stored artifact can subsequently be verified against the recorded SHA-256 digest.

### Infrastructure Diff

During recovery, InfraResc does not blindly recreate everything.

It discovers the current AWS environment and compares it with the selected snapshot.

Resources are classified primarily as:

```text
Snapshot
   │
   ├── Resource absent from AWS
   │       └── Missing
   │
   └── Resource exists
           │
           ├── Configuration differs
           │       └── Changed
           │
           └── Configuration matches
                   └── Unchanged
```

### Dependency-Aware Recovery

Recovery uses the dependency graph from the snapshot.

Resources that need recovery are ordered so that their dependencies are processed first.

For example:

```text
VPC
 │
 └── Subnet
      │
      └── Network Interface
           │
           └── EC2 Instance
```

The recovery engine therefore does not treat the infrastructure as a flat list of resources.

### Post-Recovery Verification

Recovery performs another discovery pass after attempting repairs.

The resulting infrastructure is compared against the original snapshot again.

InfraResc distinguishes between:

* resources that were successfully recovered
* resources whose recovery failed
* resources that still differ after recovery

This prevents a failed resource from incorrectly making unrelated successful recovery operations appear invalid.

---

## Typical Workflow

A normal disaster-recovery workflow looks like this:

```text
1. Authenticate with AWS
        │
        ▼
2. Discover infrastructure
        │
        ▼
3. Build relationships
        │
        ▼
4. Generate dependency graph
        │
        ▼
5. Capture configuration
        │
        ▼
6. Encrypt snapshot
        │
        ▼
7. Store snapshot on physical media
        │
        ▼
8. Verify media integrity
        │
        ▼
        ...
        │
        ▼
9. Detect infrastructure changes
        │
        ▼
10. Recover missing / changed resources
        │
        ▼
11. Verify recovered infrastructure
```

## Design Principles

### Cloud State Is Not the Backup

The AWS account is treated as the live environment.

The recovery snapshot is an independent representation of the infrastructure state.

### Identity Matters

InfraResc uses canonical resource identities so relationships and configuration can remain stable across discovery, snapshotting, diffing, and recovery.

### Dependencies Matter

Infrastructure resources are connected.

Recovery therefore follows dependency order rather than arbitrary resource order.

### Recovery Must Be Verifiable

Creating a resource is not enough.

InfraResc performs post-recovery discovery and comparison to determine whether resources that were successfully recovered actually match the expected state.

### Offline Storage

Snapshots can be moved outside the cloud environment onto portable physical storage.

This gives the recovery artifact a separate failure domain from the infrastructure it describes.

---

## Project Status

InfraResc is under active development.

Some AWS resource types and recovery providers may not yet have complete snapshot/recovery support. When a resource cannot be captured by the snapshot layer, InfraResc records a warning rather than silently pretending that the resource was fully backed up.

See for the current implementation coverage.
