# NETWORKWALKS-RUSHDHA-B084-WK4-WEB-APPLICATION-PENETRATION-TESTING
Networkwalks Week 4 Penetration Testing Project – An authorised web application security assessment covering reconnaissance, authentication weaknesses, PDF security analysis, metadata investigation, and sensitive information exposure.

# Networkwalks – Week 4
## Web Application Penetration Testing Report

**Organisation:** Mediroza General Hospital  
**Programme:** Networkwalks Cybersecurity Internship  
**Batch:** B804  
**Project:** Week 4 – Penetration Testing  
**Assessment Type:** Authorised Web Application Security Assessment  
**Target:** Mediroza General Hospital Web Application  
**Environment:** Kali Linux  

---

# 1. Executive Summary

This report presents the results of the Week 4 Web Application Penetration Testing Project completed as part of the Networkwalks Cybersecurity Internship.

The assessment focused on identifying security weaknesses within the Mediroza General Hospital web application and examining how multiple vulnerabilities could potentially be combined to expose sensitive organisational information.

The assessment followed a structured approach covering initial reconnaissance, authentication security, SQL injection testing, PDF document security, metadata examination and the investigation of exposed backup resources.

Several significant security weaknesses were identified throughout the exercise. These included username enumeration, SQL injection in the authentication mechanism, inadequate protection of confidential documents, weak PDF passwords, unintended information disclosure through document metadata and an exposed database backup directory.

Of particular concern was the relationship between the identified vulnerabilities. The authentication weakness provided access to the application portal, while the exposed backup resource presented a further information disclosure risk. This demonstrated how weaknesses across different components of a web application can combine to create a wider security exposure.

The assessment highlights the importance of secure authentication, appropriate input validation, effective access controls, secure document handling and proper management of backup files.

Remediation recommendations have been provided to address the identified weaknesses and strengthen the overall security posture of the application.

# 2. Assessment Overview

## 2.1 Project Objectives

The primary objectives of this assessment were to:

- Conduct initial reconnaissance to identify publicly accessible information.
- Identify potential weaknesses in the application's authentication mechanism.
- Evaluate how the application handles invalid usernames and user-supplied input.
- Assess the security of password-protected PDF documents.
- Examine document metadata for unintended information disclosure.
- Investigate exposed directories and backup resources.
- Understand the potential impact of database backup exposure.
- Classify identified vulnerabilities according to their severity.
- Recommend appropriate technical and organisational security controls.

## 2.2 Scope of Assessment

The assessment was organised into four milestones.

| Milestone | Assessment Area | Activities |
|---|---|---|
| M1 | Initial Access | Reconnaissance, login page identification, username enumeration and authentication testing |
| M2 | PDF Encryption Analysis | PDF hash extraction, wordlist-based password recovery and document decryption |
| M3 | Deep Reconnaissance | Metadata examination, backup directory investigation and database information analysis |
| M4 | Penetration Testing Report | Vulnerability classification, impact assessment and remediation recommendations |

The assessment was conducted within the scope of the assigned exercise and its stated authorisation.

## 2.3 Assessment Methodology

A milestone-based penetration testing methodology was followed.

**Phase 1 – Reconnaissance:** Initial information gathering was performed to identify relevant publicly accessible resources and potential application entry points.

**Phase 2 – Authentication Assessment:** The login mechanism was examined for username enumeration and insecure handling of user input.

**Phase 3 – Document Security Assessment:** Password-protected PDF documents were examined to evaluate their password protection and encryption security.

**Phase 4 – Information Disclosure Assessment:** Document metadata and exposed backup resources were investigated to understand the extent of potential information disclosure.

**Phase 5 – Reporting:** Findings were documented, assessed according to their potential impact and accompanied by remediation recommendations.

# 3. Tools and Technologies

The following tools and technologies supported the assessment.

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing operating environment |
| Mozilla Firefox | Web application interaction and assessment |
| WHOIS | Domain registration information gathering |
| cURL | Retrieving publicly accessible web resources |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | Wordlist-based PDF password recovery |
| John the Ripper wordlist | Extended password recovery testing |
| qpdf | Processing and decrypting password-protected PDF files |
| ExifTool | Document metadata examination |
| ChatGPT | Assistance with organising and interpreting structured exercise data |

# 4. Technical Assessment and Findings

## 4.1 Milestone 1 – Initial Access and Reconnaissance

### 4.1.1 Domain Reconnaissance

The assessment began with a WHOIS lookup to collect publicly available information associated with the target domain.

This initial activity established a baseline for the reconnaissance phase and provided an opportunity to understand the domain's registration information.

**Evidence – Figure 01: WHOIS Reconnaissance**

![WHOIS reconnaissance](./01_Whois%20Cmd%20on%20Mediroza.png)

### 4.1.2 Identification of the Login Interface

Following the initial reconnaissance, the patient portal login interface was identified.

The login page represented an important assessment point because authentication mechanisms are responsible for controlling access to restricted application functionality.

The interface was examined to understand how the application processed login requests and communicated authentication errors.

**Evidence – Figure 02: Patient Portal Login Interface**

![Patient portal login page](./02_Login%20Page.png)

### 4.1.3 Username Enumeration

Username enumeration occurs when an application provides different responses depending on whether a submitted username exists.

During the assessment, different authentication responses were observed for an invalid username and an existing account with an incorrect password.

This behaviour revealed information about valid application accounts without requiring successful authentication.

**Identified weakness:** Username Enumeration.

**Risk rating:** Medium.

**Potential impact:**
- Identification of valid user accounts.
- Reduced uncertainty for subsequent authentication attacks.
- Increased effectiveness of targeted password-guessing attempts.

**Recommendation:** Implement consistent authentication error messages. The application should not reveal whether the username or password was incorrect.

### 4.1.4 SQL Injection in the Authentication Mechanism

Further testing identified an SQL injection weakness in the login mechanism.

The application returned a database syntax error when unexpected input was submitted through the username field. This indicated that user-supplied input was not being handled safely before being incorporated into a database query.

The weakness subsequently allowed the authentication mechanism to be bypassed within the exercise.

This represented a serious failure in the application's input handling and authentication controls.

**Identified weakness:** SQL Injection Leading to Authentication Bypass.

**Risk rating:** Critical.

**Potential impact:**
- Authentication control circumvention.
- Unauthorised access to restricted application functionality.
- Potential exposure of information accessible through the compromised application.
- Possible further database compromise, depending on database permissions and application architecture.

**Recommendation:** Replace dynamically constructed SQL queries with parameterised queries or prepared statements. Apply server-side input validation and ensure that database accounts operate with the minimum privileges necessary.

### 4.1.5 Initial Access Outcome

The authentication weakness allowed access to the patient portal within the assigned exercise.

The portal provided access to three password-protected PDF documents. These documents became the focus of the next assessment milestone.

**Evidence – Figure 03: Successful Portal Access**

![Portal access evidence](./03_Login%20bypassed.png)

The result demonstrated how an authentication vulnerability can expose functionality and resources that should only be available to authorised users.

---

## 4.2 Milestone 2 – PDF Encryption and Password Security

### 4.2.1 PDF Hash Extraction

Three password-protected PDF documents were identified during the initial access phase.

The Networkwalks Hash Calculator was used to process the documents individually and extract their corresponding password hashes.

These hashes were subsequently used as inputs for the password recovery exercise.

### 4.2.2 Wordlist-Based Password Recovery

The extracted hashes were tested using the Networkwalks Password Cracker and its supplied common-password wordlist.

The initial wordlist successfully recovered the passwords for two documents.

However, the third document could not be recovered using the initial list.

An extended John the Ripper wordlist supplied for the exercise was then used, allowing the third password to be recovered.

This demonstrated the limitations of relying on a small common-password wordlist and highlighted the importance of password complexity.

### 4.2.3 PDF Decryption and Document Processing

Following password recovery, qpdf was used to create an unlocked working copy of the third PDF document.

This enabled further inspection of the document's properties and metadata during Milestone 3.

**Security observation:**

The ability to recover the document passwords through wordlist-based testing indicated that the selected passwords did not provide sufficient protection against common password recovery techniques.

**Risk rating:** High.

**Potential impact:**
- Unauthorised access to confidential documents following exposure of the encrypted files.
- Reduced effectiveness of password-based document protection.
- Potential disclosure of information contained within the documents.

**Recommendation:**

- Use strong and unique passwords for confidential documents.
- Avoid common passwords and predictable character combinations.
- Use appropriate encryption standards.
- Restrict document access through application-level authorisation rather than relying solely on PDF passwords.
- Review document distribution and storage practices.

**Public evidence limitation:**

Screenshots showing the decrypted patient reports and recovered password information have intentionally not been included in this public repository. These materials may contain confidential document content and sensitive access information. They were retained separately as assessment evidence rather than published.

---

## 4.3 Milestone 3 – Deep Reconnaissance and Information Disclosure

### 4.3.1 PDF Metadata Examination

ExifTool was used to examine the metadata of the unlocked PDF document.

The inspection identified document properties containing author information and an internal comment referring to a database backup location.

This demonstrated that document metadata can unintentionally disclose internal operational information.

Metadata is often overlooked during document preparation, even though it may contain details about document authorship, internal comments, software, creation history and other properties.

**Identified weakness:** Sensitive Information Disclosure Through Document Metadata.

**Risk rating:** Medium.

**Potential impact:**
- Disclosure of internal staff or system-related information.
- Exposure of operational details.
- Provision of useful reconnaissance information to potential attackers.
- Identification of internal resources that may require further investigation.

**Recommendation:**

Review documents before external distribution and remove unnecessary metadata, comments and internal references. Establish document sanitisation procedures for files containing confidential information.

### 4.3.2 Backup Directory Exposure

The earlier reconnaissance findings and the metadata observation provided related information that guided the investigation towards an exposed backup directory.

The directory was found to permit directory listing, allowing its contents to be viewed through a web browser.

A database backup file was visible within the directory.

This represented a significant security misconfiguration because backup resources should not be directly accessible through public web directories.

**Evidence – Figure 04: Exposed Backup Resource**

![Exposed database backup resource](./04_Visible%20Database.png)

**Identified weakness:** Publicly Accessible Backup Directory with Directory Listing Enabled.

**Risk rating:** Critical.

**Potential impact:**
- Unauthorised access to database backup files.
- Exposure of confidential organisational information.
- Potential disclosure of personal and employment-related information.
- Increased risk of data misuse and further compromise.

**Recommendation:**

- Disable directory listing on web servers.
- Remove backup files from publicly accessible web directories.
- Store backups in dedicated, access-controlled storage locations.
- Apply appropriate file and directory permissions.
- Encrypt backup files at rest.
- Implement regular reviews of publicly accessible server resources.

### 4.3.3 Database Backup Information Exposure

The exposed database backup was examined to understand the potential consequences of the directory misconfiguration.

The exercise demonstrated that database backup files can contain structured information relating to different organisational functions.

This included staff-related records and shareholder information.

The finding highlights the importance of treating database backups with the same level of protection as production databases.

**Identified weakness:** Confidential Information Exposure Through an Accessible Database Backup.

**Risk rating:** Critical.

**Potential impact:**
- Exposure of personal and employment-related information.
- Disclosure of organisational and financial records.
- Potential privacy and confidentiality violations.
- Reputational and operational consequences.
- Possible regulatory and legal implications, depending on the information and applicable requirements.

**Recommendation:**

Database backups should never be stored in publicly accessible directories. Organisations should implement restricted backup storage, encryption, access monitoring, secure retention policies and periodic security reviews.

**Public evidence limitation:**

Detailed screenshots showing database records, staff information, salary details, shareholder information and other potentially sensitive data have intentionally been withheld from this public repository.

The underlying assessment was documented, but the confidential information itself has not been reproduced or published. This ensures that the project can demonstrate the security findings without unnecessarily disclosing the information that the assessment identified as exposed.

---

# 5. Consolidated Vulnerability Assessment

The following table summarises the seven principal findings identified during the exercise.

| ID | Vulnerability | Affected Component | Severity |
|---|---|---|---|
| F-01 | Username Enumeration | Authentication | Medium |
| F-02 | SQL Injection and Authentication Bypass | Login Interface | Critical |
| F-03 | Exposure of Password-Protected PDF Documents | Patient Portal | High |
| F-04 | Weak PDF Password Protection | Document Security | High |
| F-05 | Sensitive Information in Document Metadata | PDF Documents | Medium |
| F-06 | Exposed Backup Directory and Directory Listing | Web Server | Critical |
| F-07 | Confidential Information Exposure Through Database Backup | Backup Storage | Critical |

**Severity classification:** Critical, High and Medium ratings are qualitative assessment ratings based on the potential impact and security implications observed during the exercise. They are not presented as formally calculated CVSS scores.

# 6. Risk Analysis and Business Impact

The identified vulnerabilities demonstrate that weaknesses in different application components can create a connected security risk.

The most significant concern was the combination of the authentication weakness and exposed backup resources.

The potential organisational consequences include:

### 6.1 Confidentiality Impact

Unauthorised access to confidential documents and database backups could expose information that should only be available to authorised personnel.

### 6.2 Integrity Impact

SQL injection and weaknesses in database access controls may create opportunities for unauthorised database interaction. The actual extent of modification privileges would depend on the application's database permissions.

### 6.3 Availability Impact

Although denial-of-service testing was not part of the assessment, insecure database interactions and inadequate application controls can create risks to the reliability and availability of application services.

### 6.4 Privacy and Compliance Impact

The exposure of personal and organisational information may result in privacy concerns, regulatory implications and reputational damage.

For a healthcare organisation, protecting patient-related information is particularly important because confidentiality is a fundamental requirement of healthcare information systems.

# 7. Remediation Strategy and Recommendations

The following actions are recommended to address the identified weaknesses.

## 7.1 Immediate Priority – Critical Findings

**1. Remediate SQL Injection**

- Implement prepared statements and parameterised queries.
- Avoid directly concatenating user input into SQL statements.
- Validate and sanitise input on the server side.
- Review database account permissions.
- Conduct additional testing after remediation.

**2. Secure Backup Resources**

- Remove database backups from the public web root.
- Disable directory indexing.
- Restrict backup access to authorised administrators.
- Store backup files in protected locations.
- Encrypt backup files.
- Review web server configuration for similar exposures.

**3. Investigate Potential Data Exposure**

- Determine whether confidential information was accessed by unauthorised parties.
- Review available web server and application logs.
- Identify other potentially exposed backup files.
- Follow the organisation's incident response and data breach procedures where applicable.

## 7.2 High Priority – Document Security

**4. Strengthen PDF Protection**

- Use strong, unique passwords.
- Avoid commonly used passwords.
- Apply suitable encryption standards.
- Restrict document downloads through authenticated and authorised application mechanisms.
- Review the security of previously distributed documents.

**5. Implement Secure Document Distribution**

- Store confidential documents in protected locations.
- Apply role-based access controls.
- Review document permissions regularly.
- Monitor access to sensitive documents.

## 7.3 Medium Priority – Information Disclosure

**6. Prevent Username Enumeration**

- Use generic authentication error messages.
- Apply rate limiting to repeated login attempts.
- Monitor suspicious authentication activity.
- Implement additional authentication protections where appropriate.

**7. Remove Unnecessary Document Metadata**

- Inspect documents before distribution.
- Remove internal comments and unnecessary metadata.
- Establish document sanitisation procedures.
- Educate staff about metadata-related information disclosure.

# 8. Recommended Remediation Priority Matrix

| Priority | Finding | Recommended Action |
|---|---|---|
| Immediate | SQL Injection and Authentication Bypass | Implement prepared statements and review authentication controls |
| Immediate | Exposed Backup Directory | Remove public access and disable directory listing |
| Immediate | Database Backup Information Exposure | Secure backup storage and assess potential data exposure |
| High | Weak PDF Password Protection | Strengthen encryption and password practices |
| High | Exposure of Confidential PDF Documents | Implement server-side access controls |
| Medium | Username Enumeration | Standardise authentication responses |
| Medium | Document Metadata Exposure | Implement metadata sanitisation |

The critical findings should be addressed before the application is considered ready for secure production use.

# 9. Overall Assessment Conclusion

The Networkwalks Week 4 Penetration Testing Project provided practical experience in identifying and analysing multiple web application security weaknesses.

The assessment demonstrated how an initial authentication weakness could expose restricted application resources and how further weaknesses involving document security, metadata and backup configuration could contribute to additional information disclosure.

One of the most important observations was that application security cannot be evaluated by examining individual components in isolation. Authentication, database interaction, document handling and server configuration must work together to protect organisational information.

The exercise reinforced the importance of secure coding practices, appropriate access controls, strong encryption, secure backup management and regular security assessments.

The findings and recommendations documented in this report provide a structured basis for understanding the identified weaknesses and improving the overall security of the assessed application.

# 10. Evidence Handling and Public Disclosure

This repository contains selected assessment evidence intended to demonstrate the methodology and key stages of the exercise.

Certain screenshots and supporting materials have deliberately been excluded from the public repository because they contain, or may reveal, confidential information.

The withheld materials include:

- Decrypted patient document screenshots.
- Recovered PDF passwords and related access information.
- Detailed document metadata containing internal references.
- Database records containing personal, employment-related or financial information.
- Other materials that could disclose sensitive organisational details.

These materials were not reproduced in the public report because responsible security reporting requires protecting the confidentiality of information discovered during an assessment.

The absence of these screenshots from the public repository does not indicate that the corresponding assessment stages were omitted. The relevant activities and findings are documented in this report without publishing sensitive underlying information.

---

## Project Details

**Programme:** Networkwalks Cybersecurity Internship  
**Batch:** B804  
**Project:** Week 4 – Web Application Penetration Testing  
**Assessment Focus:** Web Application Security, Authentication, SQL Injection, PDF Security and Information Disclosure  
**Platform:** Kali Linux  

**Disclaimer:** This repository is a public-facing educational summary of the assigned penetration testing exercise. It excludes confidential records, credentials, passwords, document contents and sensitive database information. Target-specific findings should only be publicly disclosed in accordance with the written authorisation and disclosure conditions established by the project owner.
