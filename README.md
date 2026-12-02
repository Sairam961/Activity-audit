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
| Microsoft Azure | Azure Blob Storage |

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

**Screenshot:** S3 bucket overview.

---

#### Step 3: Check Block Public Access
1. Open the S3 bucket.
2. Select **Permissions**.
3. Locate **Block public access (bucket settings)**.
4. Check **Block all public access**.

**Record:**
* `ON` ➔ Secure configuration
* `OFF` ➔ Potential public-access risk

**Screenshot:** Block Public Access settings.

---

#### Step 4: Check Bucket Versioning
1. Select the **Properties** tab.
2. Locate **Bucket Versioning**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:**  
Versioning helps recover previous versions of objects after accidental deletion or modification.

**Screenshot:** Bucket Versioning.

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

**Screenshot:** Default Encryption.

---

#### Step 6: Check Bucket Policy
1. Select **Permissions**.
2. Locate **Bucket policy**.
3. Check whether a bucket policy exists.

**Record:**
* Policy exists
* No policy

> **Note:** A missing bucket policy is not automatically a vulnerability. Access may be controlled through IAM and other AWS security mechanisms.

**Screenshot:** Bucket Policy section.

---

#### Step 7: Check Object Ownership and ACL
1. In **Permissions**, locate **Object Ownership**.
2. Record the current configuration.

A common secure configuration is: **Bucket owner enforced**

This means:
* ACLs are disabled.
* Objects are owned by the bucket owner.
* Access is controlled using policies.

**Screenshot:** Object Ownership.

---

#### Step 8: Check Server Access Logging
1. Go to **Properties**.
2. Locate **Server access logging**.
3. Record whether it is:
   * Enabled
   * Disabled

**Security purpose:**  
Logging helps investigate suspicious or unauthorized access to the bucket.

**Screenshot:** Server Access Logging.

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
