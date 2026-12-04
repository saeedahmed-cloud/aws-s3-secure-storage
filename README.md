# Secure S3 Storage for a Small Web-Design Studio

A private, versioned, encrypted Amazon S3 bucket for a small web-design company, with a least-privilege IAM user for day-to-day work, a lifecycle rule that moves archived files to cheaper storage, and eight access tests that prove the guardrails hold.

**Project:** Secure, organized storage solution for a small web-design company on S3.

## Scenario

The build answers six needs, in this order.

| Need | How this build answers it |
| --- | --- |
| Storage | One bucket, `saeed-secure-storage-portfolio-2026`, organized into prefixes for documents, media and archived files. |
| Preventing unauthorized access | All four Block Public Access settings on, ACLs disabled (bucket owner enforced), and a bucket policy that denies any request that is not over TLS. |
| Keeping versions | Bucket versioning enabled, so an overwritten or deleted object can be recovered instead of lost. |
| Managing old files | A lifecycle rule that moves the `archive-demo/` prefix to S3 Standard-IA after 30 days. |
| Reducing delete risk | A dedicated IAM user whose policy allows list, read and write but explicitly denies every delete action and every settings change. |
| Verifying the settings | Eight tests, run against the live bucket, with the result and the screenshot of each one recorded below. |

## Architecture

![Conceptual architecture for the portfolio project](docs/architecture.png)

*Conceptual architecture for the portfolio project.*

- **Administrator.** The account owner signs in to the AWS console and manages the bucket: settings, policies, lifecycle, and any deletion that the restricted user is not allowed to perform.
- **IAM user `S3-Storage-Client`.** The identity the company uses for daily work. It carries a customer-managed policy that allows `s3:ListBucket`, `s3:GetObject` and `s3:PutObject` on this bucket only, and explicitly denies deletes and every change to the bucket's security settings.
- **S3 bucket.** One general-purpose bucket in `us-east-1`, holding the company's prefixes.
- **Bucket settings.** Block Public Access, SSE-S3 default encryption, versioning and the lifecycle rule all apply to the same bucket.
- **Anonymous request.** A request with no credentials, made over plain HTTP, is refused: the bucket policy denies non-TLS access and nothing in the bucket is public.

## What was built

| Setting | Value |
| --- | --- |
| Bucket name | `saeed-secure-storage-portfolio-2026` |
| Region | US East (N. Virginia) `us-east-1` |
| Object Ownership | Bucket owner enforced (ACLs disabled) |
| Block Public Access | Block all public access: **On** (all four settings on) |
| Default encryption | Server-side encryption with Amazon S3 managed keys (SSE-S3), bucket key enabled |
| Versioning | Enabled (MFA delete disabled) |
| Lifecycle | Rule `archive-old-files`: prefix `archive-demo/`, transition current versions to Standard-IA at day 30 |
| Bucket policy | `DenyInsecureTransport`: deny `s3:*` on the bucket and its objects when `aws:SecureTransport` is `false` |
| IAM user | `S3-Storage-Client` with the customer-managed policy `S3-Storage-Client-Policy` attached directly |

## Access control

The restricted user's policy, attached directly to the IAM user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowListBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::saeed-secure-storage-portfolio-2026"
    },
    {
      "Sid": "AllowReadWriteObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::saeed-secure-storage-portfolio-2026/*"
    },
    {
      "Sid": "DenyDeleteAndSettingsChanges",
      "Effect": "Deny",
      "Action": [
        "s3:DeleteObject",
        "s3:DeleteObjectVersion",
        "s3:DeleteBucket",
        "s3:PutBucketPolicy",
        "s3:DeleteBucketPolicy",
        "s3:PutBucketVersioning",
        "s3:PutBucketAcl",
        "s3:PutBucketOwnershipControls",
        "s3:PutBucketPublicAccessBlock",
        "s3:PutEncryptionConfiguration",
        "s3:PutLifecycleConfiguration"
      ],
      "Resource": [
        "arn:aws:s3:::saeed-secure-storage-portfolio-2026",
        "arn:aws:s3:::saeed-secure-storage-portfolio-2026/*"
      ]
    }
  ]
}
```

What that means in practice:

| Action | Result for `S3-Storage-Client` | Why |
| --- | --- | --- |
| List the objects in the bucket | Allowed | Daily work needs to browse the company prefixes. |
| Read an object | Allowed | Reports, contracts and media have to be readable. |
| Upload or overwrite an object | Allowed | The team uploads files without asking an administrator. |
| Delete an object or a version | **Denied** | Accidental or malicious deletion is the most expensive mistake in storage. |
| Delete the bucket | **Denied** | The container itself is not the user's to remove. |
| Change the bucket policy, ACLs, ownership, encryption, versioning or lifecycle | **Denied** | The restricted user cannot weaken the security settings it is bound by. |
| List every bucket in the account | **Denied** | `s3:ListAllMyBuckets` is not granted, so the user sees only its own bucket. |

Two honest notes:

- The policy does not grant `s3:ListBucketVersions` or `s3:GetObjectVersion`, so the versioning test was performed with the administrator account. That is the expected behaviour of a least-privilege user, not a gap: the restricted user is not supposed to inspect history.
- Console access for `S3-Storage-Client` is enabled without MFA. That keeps the demo simple; in a real deployment MFA would be enforced for every console identity.

## Storage organization

```
saeed-secure-storage-portfolio-2026/
├── archive-demo/
│   └── old-file-1.txt
└── company-storage/
    ├── documents/
    │   ├── contracts/
    │   │   └── contract-sample.txt
    │   └── reports/
    │       ├── report-q1.txt        (two versions)
    │       └── test-upload.txt
    └── media/
        ├── images/
        │   └── logo-sample.jpg
        └── videos/
            └── README.txt
```

All files in the bucket are sample data. No real client information is stored.

## Lifecycle

Rule `archive-old-files` is enabled and scoped to the prefix `archive-demo/`. It transitions current versions to **S3 Standard-IA** at day 30. No expiration and no noncurrent-version action is configured, so versioning history is never silently removed.

What Standard-IA costs and limits, from the AWS S3 pricing page:

- Cheaper storage per GB than S3 Standard, in exchange for a retrieval fee when the objects are read back.
- **128 KB minimum billable object size.** Smaller objects can be stored, but each is billed as 128 KB.
- **30-day minimum storage duration.** An object deleted, overwritten or transitioned again before 30 days is billed for the remainder of the 30 days.
- S3 charges a transition request per object, so archiving many tiny files saves little. The rule pays off for the archived files this bucket is designed to hold.

## Testing

Eight tests were run against the live bucket. Tests 1 to 4 use the restricted IAM user; tests 5 and 7 are anonymous requests with no credentials; tests 6 and 8 use the administrator account.

| # | Test | Expected | Result | Evidence |
| --- | --- | --- | --- | --- |
| 1 | Upload a file as `S3-Storage-Client` to `company-storage/documents/reports/` | Upload succeeds | **Passed**: upload succeeded, 1 file, status Succeeded (the screenshot proves the upload only; the 102 B size shown is from that moment, and `test-upload.txt` is 141 B in the bucket now) | ![Test 1](docs/screenshots/07-test1-upload.png) |
| 2 | Open and download `report-q1.txt` as `S3-Storage-Client` | Content is intact | **Passed**: object opened with its full text (the current version, which includes the line added in test 6) | ![Test 2](docs/screenshots/08-test2-download.png) |
| 3 | Browse the prefixes `company-storage/documents/reports/` as `S3-Storage-Client` | Listing works, no error | **Passed**: both objects listed, no permission error | ![Test 3](docs/screenshots/09-test3-list.png) |
| 4 | Delete an object as `S3-Storage-Client` | Access denied, object stays | **Passed**: "Failed to delete objects", error `Access denied`, 0 deleted | ![Test 4](docs/screenshots/10-test4-delete-denied.png) |
| 5 | Open the object URL with no credentials | Access denied | **Passed**: XML `AccessDenied` | ![Test 5](docs/screenshots/11-test5-public-url.png) |
| 6 | Upload a second version of `report-q1.txt` and view versions (administrator) | Two versions, one current | **Passed**: two Version IDs, newest marked current | ![Test 6](docs/screenshots/12-test6-versioning.png) |
| 7 | Request the object over plain HTTP | 403 Forbidden | **Passed**: `HTTP/1.1 403 Forbidden`, `Server: AmazonS3` (curl output quoted below); the screenshot shows the `AccessDenied` response body | ![Test 7](docs/screenshots/13-test7-http-denied.png) |
| 8 | Check encryption of an object (administrator) | SSE-S3 | **Passed**: object properties show SSE-S3 | ![Test 8](docs/screenshots/14-test8-encryption.png) |

### The plain HTTP test, stated precisely

The request that produced test 7:

```
$ curl -I http://saeed-secure-storage-portfolio-2026.s3.us-east-1.amazonaws.com/company-storage/documents/contracts/contract-sample.txt
HTTP/1.1 403 Forbidden
Server: AmazonS3
Content-Type: application/xml
Date: Fri, 04 Dec 2026 19:43:14 GMT
```

The same request over HTTPS also returns 403, because the bucket is private and the request carried no credentials. So the 403 on its own does not prove that plain HTTP is blocked. What proves it is the bucket policy: `DenyInsecureTransport` denies every `s3:*` action when `aws:SecureTransport` is `false`, and an explicit deny always wins. The 403 confirms the request never receives the object; the policy is what guarantees the transport rule.

## Configuration screenshots

| | |
| --- | --- |
| Bucket and prefixes ![Bucket overview](docs/screenshots/01-bucket-overview.png) | Versioning enabled ![Versioning](docs/screenshots/02-bucket-versioning.png) |
| Block Public Access ![Public access](docs/screenshots/03-bucket-public-access.png) | Bucket policy editor, statement `DenyInsecureTransport` ![Bucket policy](docs/screenshots/04-bucket-policy.png) |
| IAM user and attached policy ![IAM user](docs/screenshots/05-iam-user-policy.png) | Lifecycle rule `archive-old-files`, scope and prefix ![Lifecycle](docs/screenshots/06-lifecycle-rule.png) |

## Notes on publishing this project

- No account identifier, credential or personal detail appears in this repository. Account identifiers and the signed-in identity are blurred in every screenshot.
- All objects are sample data created for the demo.
- The bucket, its policies and the IAM user are exactly as described here; apart from `test-upload.txt`, which is kept as sample data, no test files remain.
