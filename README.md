
# EXPERIMENT 4: ASSET-ORIENTED RISK ASSESSMENT OF AWS S3 STORAGE
# DEVELOPED BY: JEEVITHA K
# REGISTER NUMBER: 212225040149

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

### S3 Bucket Objects

<img width="1917" height="1017" alt="Screenshot 2026-12-03 095019" src="https://github.com/user-attachments/assets/90848cbe-0213-4c27-a85f-dcd5fbeab4dd" />


### Bucket Overview and Versioning

<img width="1917" height="1020" alt="Screenshot 2026-12-03 095043" src="https://github.com/user-attachments/assets/660164d2-2de8-469d-a090-d25eb0b95a5e" />


### Default Encryption

<img width="938" height="403" alt="Screenshot 2026-12-03 095221" src="https://github.com/user-attachments/assets/f3a51c6a-8fde-4835-82e6-a6a2718b1135" />


### Block Public Access

<img width="943" height="377" alt="Screenshot 2026-12-03 095342" src="https://github.com/user-attachments/assets/f64fd4c9-2c7b-419b-999a-b072dc87c8b4" />


### Bucket Policy

<img width="926" height="426" alt="Screenshot 2026-12-03 095423" src="https://github.com/user-attachments/assets/de3f5e53-8c86-4af8-b987-ee19c438d487" />


### Object Ownership and ACLs

<img width="960" height="742" alt="Screenshot 2026-12-03 095539" src="https://github.com/user-attachments/assets/2f949d12-5256-49b1-882b-ae33d13ec3e6" />


### Server Access Logging

<img width="953" height="642" alt="Screenshot 2026-12-03 095639" src="https://github.com/user-attachments/assets/8cb4d90f-871d-4994-ac38-2fa1e3f229c5" />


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



