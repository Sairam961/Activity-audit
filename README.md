# Experiment No. 4

## ASSET-ORIENTED RISK ASSESSMENT OF STORAGE ASSETS IN AWS AND AZURE

### Objective
To identify storage assets in AWS S3 and Microsoft Azure Blob Storage, identify possible vulnerabilities and threats, and assess their likelihood, impact, and risk level.

---

### 1. Software / Cloud Services Required
* AWS Account
* Microsoft Azure Account
* Web Browser
* Internet Connection

#### Cloud Services Used

| Cloud Platform | Storage Service |
| :--- | :--- |
| AWS | Amazon S3 |

---

### PART A — AWS S3 STORAGE ASSESSMENT

#### Step 1: Login to AWS
1. Open the AWS Management Console.
2. Sign in using your AWS account.
3. Search for **S3**.
4. Select **Amazon S3**.

---

#### Step 2: Select the S3 Bucket
1. Click **Buckets**.
2. Select the S3 bucket created in the previous experiment.
3. Record:
   * Bucket name
   * AWS Region
   * Number/type of objects

<img width="1280" height="574" alt="Screenshot 2026-12-02 084542" src="https://github.com/user-attachments/assets/ee38c513-ee55-4f3b-94b1-d7fb7eaa02b5" />

<img width="1277" height="578" alt="Screenshot 2026-12-02 084525" src="https://github.com/user-attachments/assets/bf5bf4a6-803e-4dde-9db8-d1877262ad7a" />

---

#### Step 3: Check Block Public Access
1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**
* `ON` ➔ Secure configuration
* `OFF` ➔ Potential public-access risk

<img width="1280" height="544" alt="Screenshot 2026-12-02 084644" src="https://github.com/user-attachments/assets/f1c51d71-1eb4-443d-ac8c-447fb7955d30" />

---

#### Step 4: Check Bucket Versioning
1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:**  
Versioning helps recover previous versions of objects after accidental deletion or modification.

<img width="1280" height="403" alt="Screenshot 2026-12-02 084712" src="https://github.com/user-attachments/assets/ceb6d1d3-094a-41b2-8fe4-3e809614b0a1" />

---

#### Step 5: Check Default Encryption
1. Stay in the **Properties** tab.
2. Locate **Default encryption**.
3. Record the encryption type.

**Possible configurations include:**
* `SSE-S3`
* `SSE-KMS`
* `DSSE-KMS`

**Security purpose:**  
Encryption protects stored data from unauthorized disclosure.

<img width="1280" height="309" alt="Screenshot 2026-12-02 084804" src="https://github.com/user-attachments/assets/085ce612-05b8-4b5d-89d7-899bed17cc4d" />

---

#### Step 6: Check Bucket Policy
1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**
* Policy exists
* No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

<img width="1280" height="596" alt="Screenshot 2026-12-02 084834" src="https://github.com/user-attachments/assets/1a88bf0f-ab04-425b-9feb-82f7f492b6f6" />

---

#### Step 7: Check Object Ownership and ACL
1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

A common secure configuration is: **Bucket owner enforced**

This means:
* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

<img width="1280" height="212" alt="Screenshot 2026-12-02 084855" src="https://github.com/user-attachments/assets/553155b7-6b4e-4f68-b0d3-4f279e297f5b" />

---

#### Step 8: Check Server Access Logging
1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:**  
Logging helps investigate suspicious or unauthorized access to the bucket.

<img width="1280" height="197" alt="Screenshot 2026-12-02 085003" src="https://github.com/user-attachments/assets/838a27b0-fe30-4426-a71b-868dccde1bda" />

---

### PART B — AWS RISK ASSESSMENT

After checking the S3 configuration, identify possible vulnerabilities and threats.

#### Risk Formula
`Risk Score = Likelihood × Impact`

Use the following scale:

#### Likelihood

| Score | Description |
| :---: | :--- |
| 1 | Very Low |
| 2 | Low |
| 3 | Medium |
| 4 | High |
| 5 | Very High |

#### Sample AWS Risk Assessment
Students must use their **actual configuration** while preparing the final table.

| Asset | Vulnerability | Threat | Likelihood | Impact | Risk Score | Risk Level | Recommended Mitigation |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| S3 Bucket | Versioning disabled | Accidental/malicious data deletion | 3 | 4 | 12 | High | Enable versioning |
| S3 Bucket | Access logging disabled | Difficult investigation of unauthorized activity | 3 | 3 | 9 | Medium | Enable appropriate logging |
| S3 Bucket | Public access enabled* | Unauthorized data access | 4 | 5 | 20 | Critical | Enable Block Public Access |
| S3 Bucket | Weak access permissions* | Unauthorized modification/access | 3 | 4 | 12 | High | Apply least privilege |

---

### Result
The storage assets in AWS S3 were identified and analyzed. Various security configurations, vulnerabilities, threats, likelihood, and impacts were evaluated. Risk scores were calculated using the Likelihood × Impact method, and appropriate security mitigation measures were recommended.
