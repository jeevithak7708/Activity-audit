
# EXPERIMENT 4: ASSET-ORIENTED RISK ASSESSMENT OF AWS S3 STORAGE

## 1. AIM

To identify the storage assets in an Amazon S3 bucket, examine the configured security controls, assess possible risks, and recommend suitable mitigation measures.

## 2. INTRODUCTION

Amazon Simple Storage Service (Amazon S3) is an object storage service used to store and retrieve data. This experiment examines an S3 bucket and its security configuration. The assessment focuses on public access settings, versioning, encryption, bucket policy, object ownership, ACLs, and server access logging.

## 3. AWS ENVIRONMENT DETAILS

| No. | Item | Observed Value |
|---|---|---|
| 1 | Cloud Provider | Amazon Web Services (AWS) |
| 2 | Storage Service | Amazon S3 |
| 3 | Bucket Name | jeevithak-cloud-storage-001 |
| 4 | AWS Region | Asia Pacific (Mumbai) |
| 5 | Region Code | ap-south-1 |
| 6 | Number of Stored Objects | 4 |
| 7 | Storage Class | S3 Standard |

## 4. STORED ASSET INVENTORY

| No. | Object Name | File Type | Storage Service |
|---|---|---|---|
| 1 | CLOUD SECURITY1.pdf | PDF | Amazon S3 |
| 2 | cloud.doc | DOC | Amazon S3 |
| 3 | Screenshot 2026-09-14 231137.png | PNG | Amazon S3 |
| 4 | student.txt | TXT | Amazon S3 |

## 5. AWS CONFIGURATION SCREENSHOTS

### Figure 1: S3 Bucket Objects

![Figure 1](screenshots/01-s3-objects.png)

### Figure 2: Bucket Overview and Versioning

![Figure 2](screenshots/02-bucket-overview-and-versioning.png)

### Figure 3: Default Encryption

![Figure 3](screenshots/03-default-encryption.png)

### Figure 4: Block Public Access

![Figure 4](screenshots/04-block-public-access.png)

### Figure 5: Bucket Policy

![Figure 5](screenshots/05-bucket-policy.png)

### Figure 6: Object Ownership and ACLs

![Figure 6](screenshots/06-object-ownership.png)

### Figure 7: Server Access Logging

![Figure 7](screenshots/07-server-access-logging.png)

## 6. SECURITY CONFIGURATION ASSESSMENT

| No. | Security Control | Actual Observation | Security Interpretation |
|---|---|---|---|
| 1 | Block Public Access | ON | Public access is blocked by this protective setting. |
| 2 | Bucket Versioning | Disabled | Previous object versions are not retained by S3 versioning. |
| 3 | Default Encryption | SSE-S3 | Server-side encryption with Amazon S3 managed keys is enabled for new objects. |
| 4 | Bucket Key | Enabled | Bucket Key is enabled in the encryption settings. |
| 5 | Bucket Policy | No policy to display | No bucket policy is configured. This is not automatically a vulnerability. |
| 6 | Object Ownership | Bucket owner enforced | The bucket owner owns the objects in this bucket. |
| 7 | ACLs | Disabled | Access is controlled through policies rather than ACLs. |
| 8 | Server Access Logging | Disabled | Server access request logging is not configured for this bucket. |

## 7. RISK ASSESSMENT

Risk Score = Likelihood × Impact

Likelihood and Impact are estimated on a scale of 1 to 5.

| No. | Identified Risk | Likelihood | Impact | Risk Score | Risk Level |
|---|---|---:|---:|---:|---|
| 1 | Versioning Disabled | 3 | 4 | 12 | High |
| 2 | Server Access Logging Disabled | 3 | 3 | 9 | Medium |

### Risk Level Classification

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

Note: These scores are preliminary qualitative estimates, not measured probabilities. Block Public Access is enabled, so public access is treated as a protected control rather than a confirmed vulnerability.

## 8. RISK MITIGATION RECOMMENDATIONS

| No. | Identified Risk or Control | Recommended Mitigation |
|---|---|---|
| 1 | Versioning Disabled | Enable S3 Versioning if recovery of previous object versions is required. |
| 2 | Server Access Logging Disabled | Configure server access logging or an appropriate audit mechanism. |
| 3 | Public Access Protection | Keep Block Public Access enabled unless a documented requirement needs otherwise. |
| 4 | Encryption | Keep default SSE-S3 encryption enabled for new objects. |
| 5 | Permissions | Review IAM permissions and bucket policies regularly. |
| 6 | Object Ownership and ACLs | Keep Bucket owner enforced and ACLs disabled unless a specific use case requires a change. |

## 9. RESULT

The asset-oriented risk assessment of the Amazon S3 bucket jeevithak-cloud-storage-001 was completed. Four stored objects and the bucket's security settings were examined. Block Public Access and SSE-S3 encryption were enabled, while bucket versioning and server access logging were disabled. The main improvement areas identified were enabling versioning where recovery is required and configuring suitable access logging. Recommended mitigation measures were documented.

---

**END OF EXPERIMENT 4**
