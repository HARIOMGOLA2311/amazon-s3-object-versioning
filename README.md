# Enable Versioning in Amazon S3
### Protecting and Recovering Objects in Amazon S3

An academic project demonstrating how **Amazon S3 Versioning** helps preserve earlier versions of objects and recover data after accidental overwrites or deletions.

## Project overview

Amazon Simple Storage Service (Amazon S3) is an object storage service. When Bucket Versioning is enabled, S3 keeps multiple variants of an object in the same bucket. Each stored version has a version ID, so an earlier state can be retrieved when needed.

This project follows the AWS Management Console workflow to enable versioning on an existing S3 bucket and describes how to verify version creation and recovery.

## Aim

To enable Versioning on an Amazon S3 bucket and demonstrate how object versions can be retained and recovered.

## Objectives

- Understand the purpose of S3 Versioning.
- Enable Bucket Versioning on a selected S3 bucket.
- Observe that uploading or editing an object creates another version.
- Retrieve an earlier object version using its version ID.
- Understand protection against accidental overwrites and deletions.
- Explore lifecycle rules and MFA Delete as additional management and protection options.
- Understand how retained object history can support auditing and data governance.

## Requirements

- An active AWS account.
- Access to the AWS Management Console.
- Amazon S3.
- Internet connectivity.
- An S3 bucket and a test object.

> **Important:** Enabling versioning does not recreate historical versions of objects that were uploaded before versioning was enabled.

## Implementation: AWS Console steps

1. Sign in to the AWS Management Console.
2. Open **Amazon S3**.
3. Select the bucket you want to use.
4. Open the bucket's **Properties** tab.
5. Find **Bucket Versioning** and choose **Edit**.
6. Select **Enable**.
7. Save the changes.

## Version creation and recovery demonstration

Use a non-critical test file (for example, `data.txt`):

1. Upload `data.txt` to the versioning-enabled bucket. This creates the first version.
2. Edit the file and upload it again with the same object key. S3 stores another version.
3. Open the object's version history and note the version IDs.
4. Select an earlier version to retrieve the previous content.

Expected behavior: the latest version is the current object version, while earlier versions remain available for retrieval. This is the test scenario described by the project synopsis; run it in your own AWS bucket to capture actual screenshots and results.

## Object version flow

```text
Upload object
     |
     v
 Version 1
     |
 Edit and upload the same object key
     |
     v
 Version 2 (latest/current)
     |
 Earlier versions remain retrievable by version ID
```

## Benefits and applications

- **Recovery:** retrieve an earlier object version after an accidental overwrite.
- **Deletion protection:** version history can help recover objects after accidental deletion.
- **Audit support:** retain historical object states for troubleshooting and reviews.
- **Data governance:** maintain a history of changes to important files.

Typical use cases include protecting business documents, recovering incorrectly updated files, retaining historical datasets, and supporting troubleshooting.

## Additional protection and storage management

- **Lifecycle rules:** consider rules to transition or expire older versions and manage storage costs.
- **MFA Delete:** may be considered as an additional protection for version deletion, where supported and appropriately configured.

Versioning can increase storage usage because multiple object versions are retained. Review AWS pricing and configure lifecycle policies according to your retention needs.

## Project scope

This repository documents the S3 Versioning concept and the AWS Console-based procedure described in the project synopsis. It does not contain an automated deployment script or claim that an AWS environment has been configured by this repository.

## Future scope

- Configure lifecycle rules for older object versions.
- Study MFA Delete for critical buckets.
- Develop recovery procedures for different data-loss scenarios.
- Evaluate storage-cost optimization for buckets with many retained versions.

## References

- [Amazon S3 documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Using versioning in S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

---

**Project:** Enable Versioning in Amazon S3 — Protecting and Recovering Objects in Amazon S3  
**Contributor:** Hariom Gola  
