
# 🔐 Implement Role-Based Identity Security with Microsoft Entra ID

## 📌 Project Overview

This project demonstrates the implementation of an enterprise-style Identity and Access Management (IAM) environment using Microsoft Entra ID.

The lab simulates an organization in which employees are provisioned with individual cloud identities, organized into department-based security groups, and governed by differentiated authentication requirements based on their organizational responsibilities.

Using Microsoft Entra Conditional Access and authentication strengths, a custom security policy was designed to require phishing-resistant Multi-Factor Authentication (MFA) for members of an IT administration group accessing Azure management resources.

Standard users remain subject to Microsoft's mandatory Azure MFA requirements, while members of the targeted IT Admins group must satisfy a stronger authentication requirement using an approved phishing-resistant method, such as a FIDO2 passkey.

Microsoft Entra ID sign-in logs serve as the primary source of evidence for validating authentication methods and Conditional Access policy enforcement.

---

## 🎬 Project Demonstration

<!-- Insert project demonstration video link here -->

The project demonstration covers:

- Microsoft Entra ID user provisioning.
- Department-based security group management.
- Authentication strength configuration.
- FIDO2 passkey registration.
- Conditional Access policy implementation.
- Standard and phishing-resistant authentication testing.
- Authentication and sign-in log analysis.

---

## 🎯 Project Objectives

- Configure a cloud-based Microsoft Entra ID environment.
- Provision and manage enterprise-style user identities.
- Organize users into department-based security groups.
- Configure group-based Conditional Access policies.
- Implement differentiated authentication requirements.
- Enable and register FIDO2 passkeys.
- Enforce phishing-resistant MFA for targeted users.
- Validate authentication strength enforcement.
- Analyze authentication events and policy evaluation results.
- Demonstrate Zero Trust identity security principles.
---

## 🛠️ Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure and resource management |
| Microsoft Entra ID | Cloud identity and access management |
| Microsoft Entra ID P2 | Advanced identity security capabilities |
| Microsoft Entra Security Groups | Group-based identity and policy management |
| Conditional Access | Context-aware access policy enforcement |
| Authentication Strengths | Authentication method requirements |
| Multi-Factor Authentication | Additional identity verification |
| FIDO2 Passkeys | Phishing-resistant authentication |
| Microsoft Authenticator | Authentication and supported passkey registration |
| Entra ID Sign-in Logs | Authentication monitoring and policy validation |
| Azure Portal | Cloud resource administration |

---

## ✨ Key Features

- Centralized cloud identity administration.
- Enterprise-style user provisioning.
- Department-based security group organization.
- Group-targeted Conditional Access policies.
- Differentiated authentication requirements.
- Phishing-resistant MFA enforcement.
- FIDO2 passkey authentication.
- Report-only policy evaluation.
- Authentication telemetry analysis.
- Conditional Access policy validation.
- Zero Trust identity security implementation.
---

## 🧠 Skills Demonstrated

- Identity and Access Management (IAM)
- Identity security administration
- Cloud security administration
- User account provisioning
- Security group management
- Conditional Access configuration
- Authentication strength enforcement
- FIDO2 passkey authentication
- Phishing-resistant MFA
- Zero Trust security principles
- Authentication log analysis
- Security policy testing and validation
- Security auditing
- Technical troubleshooting

---

## 🏢 Business Scenario

An organization uses Microsoft Entra ID as its centralized identity provider for managing employee access to cloud applications and Azure management resources.

Although Microsoft independently enforces MFA for Azure management, the organization requires stronger authentication controls for employees whose responsibilities involve sensitive administrative operations.

The security team must implement an identity security policy that:

- Maintains standard MFA requirements for general employees.
- Requires phishing-resistant MFA for designated IT personnel.
- Applies authentication requirements based on security group membership.
- Prevents standard MFA methods alone from satisfying the stronger administrative authentication policy.
- Provides authentication telemetry for security monitoring and auditing.

This lab simulates the implementation and validation of these requirements within a controlled Microsoft Entra ID environment.

---

## 🏗️ Lab Architecture

The environment consists of three test identities, two department-based security groups, and a custom Conditional Access policy enforcing phishing-resistant authentication for the IT Admins group.




Microsoft's mandatory Azure MFA requirements apply independently of the custom Conditional Access policy.

The custom policy introduces an additional authentication strength requirement for the IT Admins group.

Other applicable authentication and authorization controls remain in effect.

---

## 💻 Lab Environment

| Component | Configuration |
|---|---|
| Cloud Provider | Microsoft Azure |
| Identity Provider | Microsoft Entra ID |
| License | Microsoft Entra ID P2 Trial |
| Test Users | 3 |
| Security Groups | 2 |
| Group Membership Type | Assigned |
| Primary Security Control | Conditional Access |
| Authentication Strength | Phishing-resistant MFA |
| Phishing-Resistant Method | FIDO2 Passkey |
| Target Resource | Windows Azure Service Management API |
| Policy Evaluation | Report-only and enforced |
| Monitoring | Microsoft Entra ID Sign-in Logs |
| Security Assessment | Microsoft Defender for Cloud |

---

# 🚀 Project Implementation

## 1. Configure the Azure and Microsoft Entra ID Environment

The first phase involved establishing the cloud environment required for identity administration and Conditional Access configuration.

Microsoft Azure provided the cloud management environment, while Microsoft Entra ID served as the centralized identity provider.

### Management Portals

| Portal | URL |
|---|---|
| Azure Portal | https://portal.azure.com |
| Microsoft Entra Admin Center | https://entra.microsoft.com |
| Microsoft Security Information | https://mysignins.microsoft.com/security-info |

The Microsoft Entra admin center was used to manage identities, security groups, authentication methods, Conditional Access policies, and authentication logs.

### Microsoft Entra ID Licensing

A Microsoft Entra ID P2 trial was selected to provide access to advanced identity security capabilities.

Microsoft Entra ID Free supports basic user and group management, while standard Conditional Access capabilities require Microsoft Entra ID P1 or an eligible higher-tier license.

Microsoft Entra ID P2 additionally provides advanced identity protection and risk-based security capabilities.

### Configuration Summary

- Established the Azure lab environment.
- Accessed the Microsoft Entra admin center.
- Explored identity administration and protection features.
- Activated the Microsoft Entra ID P2 trial.
- Reviewed licensing requirements for Conditional Access.

Appropriate licenses must be assigned to users benefiting from Conditional Access.

### Implementation Evidence

**Microsoft Entra Admin Center**

![Entra Admin Center](screenshots/01-entra-admin-center.png)

**Microsoft Entra ID P2 Licensing**

![Entra ID P2 License](screenshots/02-entra-id-p2-license.png)

---

## 2. Provision Enterprise-Style User Identities

Three cloud-based test identities were provisioned to simulate employees within an enterprise environment.

Each user was assigned a unique User Principal Name (UPN) and relevant organizational attributes.

### User Directory

| Display Name | Username | Job Title | Intended Function |
|---|---|---|---|
| Alex Johnson | alex | Not assigned | General test identity |
| Sam Lee | sam | IT Admin | IT department employee |
| Jordan Rivera | jordan | Marketing | Marketing department employee |

### User Principal Names

```text
alex@<tenant>.onmicrosoft.com
sam@<tenant>.onmicrosoft.com
jordan@<tenant>.onmicrosoft.com
```

The tenant domain has been replaced with a placeholder for privacy.

### User Provisioning

User identities were created through the Microsoft Entra admin center.

```text
Microsoft Entra Admin Center
└── Entra ID
    └── Users
        └── All users
            └── New user
```

The following attributes were configured where applicable:

- Display name
- User principal name
- Temporary password
- Job title
- Account status

Temporary credentials were generated during provisioning and were intended to be replaced during initial authentication.

No passwords or authentication secrets are included in this repository.

### User Profile Analysis

The available user profile sections were reviewed to understand the relationship between identity attributes, authentication methods, group memberships, and administrative permissions.

| Profile Section | Purpose |
|---|---|
| Properties | Stores user and organizational attributes |
| Groups | Displays security group memberships |
| Assigned Roles | Displays administrative directory roles |
| Authentication Methods | Displays registered authentication methods |
| Sign-in Logs | Records authentication activity |
| Licenses | Displays assigned product licenses |

Assigning an IT Admin job title does not automatically grant administrative privileges.

Administrative permissions must be configured independently using Microsoft Entra roles or Azure Role-Based Access Control (RBAC).

### Implementation Evidence

**Provisioned User Directory**

![User Directory](screenshots/03-user-directory.png)

**Sam Lee User Profile**

![User Profile](screenshots/04-user-profile.png)

---

## 3. Organize Users into Department-Based Security Groups

Security groups were created to organize identities according to their simulated organizational responsibilities.

Group-based policy assignments provide a scalable alternative to configuring security requirements individually for each employee.

### Security Group Configuration

| Group Name | Group Type | Membership Type | Members |
|---|---|---|---|
| IT Admins | Security | Assigned | Sam Lee |
| Marketing Team | Security | Assigned | Jordan Rivera |

Alex Johnson remained outside both custom groups as an additional control identity.

### IT Admins Security Group

```text
Group Name: IT Admins
Group Type: Security
Membership Type: Assigned
Member: Sam Lee
Purpose: Targeted administrative authentication policy
```

The IT Admins group represents employees subject to stronger authentication requirements when accessing Azure management resources.

### Marketing Team Security Group

```text
Group Name: Marketing Team
Group Type: Security
Membership Type: Assigned
Member: Jordan Rivera
Purpose: Standard employee authentication comparison
```

The Marketing Team group represents employees outside the scope of the custom phishing-resistant authentication policy.

### Directory Structure

```text
Microsoft Entra ID
│
├── IT Admins
│   └── Sam Lee
│
├── Marketing Team
│   └── Jordan Rivera
│
└── Unassigned Test User
    └── Alex Johnson
```

### Membership Verification

Both security groups were reviewed to confirm that the intended users were assigned correctly.

Accurate group membership is essential because Conditional Access policies evaluate group assignments when determining whether a user is within the scope of a security policy.

Security group membership alone does not grant administrative permissions. The IT Admins group serves as a Conditional Access policy-targeting mechanism in this lab.

### Implementation Evidence

**Configured Security Groups**

![Security Groups](screenshots/05-security-groups.png)

**IT Admins Group Membership**

![IT Admins Members](screenshots/06-it-admins-members.png)

**Marketing Team Group Membership**

![Marketing Team Members](screenshots/07-marketing-team-members.png)

---

## 4. Evaluate Existing Authentication Requirements

The original design of this project focused on requiring standard MFA for members of the IT Admins security group.

However, Microsoft independently enforces MFA for Azure management resources.

As a result, users outside the original custom Conditional Access policy may still receive MFA prompts when accessing the Azure Portal.

This created a limitation in the original testing methodology because the presence or absence of an MFA prompt could not reliably demonstrate selective policy enforcement.

### Original Authentication Design

| User | Custom MFA Policy | Microsoft Mandatory MFA |
|---|---|---|
| Sam Lee | Applied | Applicable |
| Jordan Rivera | Not applied | Applicable |

Both users could receive MFA challenges despite having different custom Conditional Access policy assignments.

### Revised Security Design

To address this limitation, the project was redesigned to enforce different authentication strengths rather than attempting to differentiate users based solely on whether MFA was required.

| User | Group | Authentication Requirement |
|---|---|---|
| Sam Lee | IT Admins | Phishing-resistant MFA |
| Jordan Rivera | Marketing Team | Standard MFA permitted |
| Alex Johnson | Unassigned | Standard MFA permitted |

The revised design preserves Microsoft's mandatory MFA requirements while introducing a stronger authentication control for the targeted administrative group.

This approach better reflects modern enterprise identity security practices and Zero Trust principles.

---

## 5. Explore Microsoft Entra Authentication Strengths

Authentication strengths allow organizations to specify which authentication method combinations are acceptable when accessing protected resources.

Unlike a standard MFA requirement, an authentication strength can restrict users to approved authentication methods that provide a designated level of security.

### Built-In Authentication Strengths

Microsoft Entra ID provides three built-in authentication strengths.

| Authentication Strength | Description |
|---|---|
| Multifactor Authentication | Accepts supported MFA method combinations |
| Passwordless MFA | Requires supported passwordless authentication methods |
| Phishing-Resistant MFA | Requires supported authentication methods resistant to credential phishing |

### Authentication Method Comparison

| Authentication Method | Standard MFA | Phishing-Resistant MFA |
|---|---|---|
| Password + SMS verification | Supported combination | No |
| Password + Authenticator push | Supported combination | No |
| Microsoft Authenticator passwordless phone sign-in | Yes | No |
| FIDO2 Passkey | Yes | Yes |
| Windows Hello for Business | Yes | Yes |
| Multifactor certificate-based authentication | Yes | Yes |

Authentication method availability depends on tenant configuration, device compatibility, and applicable authentication policies.

### Selected Authentication Strength

```text
Authentication Strength: Phishing-resistant MFA
Target Group: IT Admins
Selected Authentication Method: FIDO2 Passkey
```

Phishing-resistant MFA was selected because it provides stronger protection against credential phishing and adversary-in-the-middle authentication attacks than conventional password-based MFA combinations.

FIDO2 authentication uses public-key cryptography and binds authentication to the legitimate service origin.

### Implementation Evidence

**Built-In Authentication Strengths**

![Authentication Strengths](screenshots/08-authentication-strengths.png)

**Phishing-Resistant Authentication Strength**

![Phishing Resistant MFA](screenshots/09-phishing-resistant-mfa.png)

---

## 6. Configure FIDO2 Passkey Authentication

The next phase involved making a supported phishing-resistant authentication method available to the targeted users.

FIDO2 passkeys were selected as the authentication method for satisfying the custom Conditional Access policy.

### Authentication Method Navigation

```text
Microsoft Entra Admin Center
└── Entra ID
    └── Authentication methods
        └── Policies
            └── Passkey (FIDO2)
```

### Authentication Method Configuration

| Setting | Configuration |
|---|---|
| Authentication Method | Passkey (FIDO2) |
| Policy State | Enabled |
| Target Group | IT Admins |
| Intended User | Sam Lee |
| Authentication Purpose | Phishing-resistant MFA |

The authentication method policy was configured to make passkey authentication available to the IT Admins group while preserving existing authentication method assignments.

Enabling an authentication method does not automatically require users to authenticate with that method.

Conditional Access is responsible for enforcing the required authentication strength.

### FIDO2 Authentication Concepts

FIDO2 authentication uses public-key cryptography instead of relying exclusively on reusable passwords.

During registration, a credential is associated with the legitimate authentication service.

During authentication, the authenticator uses the private credential to prove possession without transmitting the private key to the service.

This origin-bound authentication model provides protection against common credential phishing techniques.

### Implementation Evidence

**Passkey Authentication Method Policy**

![Passkey Policy](screenshots/10-passkey-authentication-policy.png)

**Passkey Target Group Configuration**

![Passkey Target Group](screenshots/11-passkey-target-group.png)

---

## 7. Register a Passkey for the Targeted Test User

Before enforcing the stronger authentication requirement, the targeted test identity needed a compatible authentication method registered.

Sam Lee was selected as the pilot user because the account belongs to the IT Admins security group.

### Registration Portal

```text
https://mysignins.microsoft.com/security-info
```

### Registration Workflow

The registration process involved:

1. Authenticating as Sam Lee.
2. Accessing the Security info portal.
3. Completing any existing authentication requirements.
4. Selecting the supported passkey registration option.
5. Registering a compatible FIDO2 passkey.
6. Verifying that the authentication method was associated with the correct test identity.

A supported Microsoft Authenticator passkey can be used where compatible with the tenant and device configuration.

### Registration Summary

| Parameter | Configuration |
|---|---|
| User | Sam Lee |
| Security Group | IT Admins |
| Authentication Method | FIDO2 Passkey |
| Intended Authentication Strength | Phishing-resistant MFA |
| Registration Verification | [Insert observed result] |

Authentication method registration was performed before enabling the stronger Conditional Access requirement to reduce the risk of account lockout.

### Implementation Evidence

**Passkey Registration Option**

![Passkey Registration](screenshots/12-passkey-registration.png)

**Registered Authentication Method**

![Registered Passkey](screenshots/13-registered-passkey.png)

> Authentication QR codes, verification codes, credentials, and other authentication secrets are excluded from publicly shared evidence.

---

## 8. Implement a Phishing-Resistant Conditional Access Policy

A custom Conditional Access policy was designed to enforce phishing-resistant MFA for members of the IT Admins group when accessing Azure management resources.

Conditional Access evaluates applicable identity, resource, and contextual signals to determine whether additional access requirements must be satisfied.

### Policy Configuration

| Setting | Configuration |
|---|---|
| Policy Name | CA001 - Require Phishing-Resistant MFA for IT Admins |
| Included Users | IT Admins security group |
| Marketing Team | Outside policy scope |
| Target Resource | Windows Azure Service Management API |
| Access Control | Grant access |
| Grant Requirement | Require authentication strength |
| Authentication Strength | Phishing-resistant MFA |
| Additional Conditions | None configured |
| Initial Policy State | Report-only |
| Intended Final State | On |

The original standard MFA policy can remain in place during controlled testing.

The stronger authentication policy introduces an additional requirement rather than attempting to override Microsoft's mandatory MFA enforcement.

### Policy Logic

```text
IF
    User is a member of the IT Admins security group

AND
    User requests access to Azure management resources

THEN
    Require phishing-resistant MFA
```

Standard password-based MFA combinations alone do not satisfy the selected authentication strength.

Users outside the IT Admins group are not subject to this specific custom authentication strength requirement.

### Conditional Access Decision Flow

```mermaid
flowchart TD
    A[Authentication Request]
    A --> B{Member of IT Admins?}

    B -->|Yes| C{Azure Management Resource?}
    B -->|No| D[Custom Policy Not Applied]

    C -->|Yes| E[Require Phishing-Resistant MFA]
    C -->|No| D

    E --> F{Authentication Strength Satisfied?}

    F -->|Yes| G[Custom Grant Requirement Satisfied]
    F -->|No| H[Additional Authentication Required]

    H --> I{Approved Method Completed?}

    I -->|Yes| G
    I -->|No| J[Access Not Granted]

    D --> K[Evaluate Other Applicable Controls]
    G --> K

    K --> L[Final Authentication and Access Decision]
```

### Policy Scope

The policy targets:

- Members of the IT Admins security group.
- Authentication requests involving Azure management resources.
- Authentication methods satisfying phishing-resistant MFA.

The policy does not directly target:

- Members of the Marketing Team group.
- Alex Johnson, who is outside the targeted group.
- Resources outside the configured resource scope.

Other Conditional Access policies and Microsoft-managed authentication requirements remain applicable.

### Implementation Evidence

**Conditional Access Policy Overview**

![Conditional Access Policy](screenshots/14-conditional-access-policy.png)

**User and Group Assignments**

![Policy User Assignments](screenshots/15-policy-user-assignments.png)

**Azure Management Target Resource**

![Target Resource](screenshots/16-target-resources.png)

**Authentication Strength Grant Control**

![Authentication Strength Grant](screenshots/17-authentication-strength-grant.png)

---

## 9. Evaluate the Policy Using Report-Only Mode

Before enabling enforcement, the custom Conditional Access policy was designed to undergo a controlled evaluation using report-only mode.

Report-only mode allows administrators to evaluate how a policy would affect authentication events without enforcing the configured grant controls.

### Deployment Workflow

```mermaid
flowchart LR
    A[Configure Policy] --> B[Report-Only Mode]
    B --> C[Generate Test Sign-ins]
    C --> D[Review Policy Evaluation]
    D --> E{Configuration Validated?}
    E -->|Yes| F[Enable Policy]
    E -->|No| G[Review Configuration]
    G --> B
```

### Pre-Enforcement Validation

The following configuration items should be verified before enabling the policy:

- Correct security group assignments.
- Correct target resource.
- Appropriate authentication strength.
- Compatible authentication method registration.
- Appropriate user licensing.
- Primary administrator outside the test policy scope.
- Emergency access account protection.
- Existing authentication policy compatibility.

### Report-Only Evaluation

| Test User | Expected Policy Evaluation | Observed Result |
|---|---|---|
| Sam Lee | Policy within scope | [Insert result] |
| Jordan Rivera | Policy not applied | [Insert result] |
| Alex Johnson | Policy not applied | [Insert result] |

Report-only evaluation does not actively require the user to complete the new authentication strength.

After successful configuration validation, the policy can be changed from Report-only to On.

### Implementation Evidence

**Report-Only Policy Configuration**

![Report Only Policy](screenshots/18-report-only-policy.png)

**Report-Only Evaluation Results**

![Report Only Results](screenshots/19-report-only-results.png)

**Enabled Conditional Access Policy**

![Enabled Policy](screenshots/20-enabled-policy.png)

---

## 10. Test Differentiated Authentication Experiences

Authentication testing was designed to validate whether the custom Conditional Access policy enforces different authentication requirements based on security group membership.

Separate private browser sessions were used to reduce interference from existing browser authentication sessions.

The objective was not to eliminate Microsoft's mandatory MFA requirements, but to demonstrate that standard MFA alone is insufficient for the targeted IT Admins group.

### Test Case 1 — Standard User Authentication

| Parameter | Value |
|---|---|
| Test ID | TC-001 |
| User | Jordan Rivera |
| Security Group | Marketing Team |
| Target Resource | Azure Portal |
| Authentication Method | Standard MFA |
| Custom Policy Scope | Not included |
| Expected Result | Standard MFA accepted |
| Observed Result | [Insert observed result] |

#### Test Objective

Verify that a user outside the custom Conditional Access policy can satisfy applicable authentication requirements using an approved standard MFA method.

#### Test Procedure

1. Initiate a new private browser session.
2. Access the Azure Portal.
3. Authenticate using Jordan Rivera's test identity.
4. Complete the applicable standard MFA requirement.
5. Review the resulting authentication outcome.
6. Record the corresponding sign-in event.

#### Expected Behavior

Jordan Rivera should remain outside the custom phishing-resistant MFA policy.

Standard MFA should satisfy the authentication requirement, provided no other applicable policy requires a stronger authentication method.

#### Evidence

![Jordan Standard MFA](screenshots/21-jordan-standard-mfa.png)

---

### Test Case 2 — Targeted User with Standard MFA

| Parameter | Value |
|---|---|
| Test ID | TC-002 |
| User | Sam Lee |
| Security Group | IT Admins |
| Target Resource | Azure Portal |
| Authentication Method | Standard MFA |
| Custom Policy Scope | Included |
| Expected Result | Stronger authentication required |
| Observed Result | [Insert observed result] |

#### Test Objective

Verify that conventional MFA alone cannot satisfy the phishing-resistant authentication strength required by the custom Conditional Access policy.

#### Test Procedure

1. Initiate a separate private browser session.
2. Access the Azure Portal.
3. Authenticate using Sam Lee's test identity.
4. Attempt standard authentication if the method is offered.
5. Observe the resulting authentication requirement.
6. Document the stronger authentication prompt or restriction.

#### Expected Behavior

The custom Conditional Access policy should require an authentication method that satisfies phishing-resistant MFA.

Standard password and Authenticator push verification alone should not satisfy the configured authentication strength.

Depending on the authentication flow, Microsoft Entra ID may offer the registered passkey immediately instead of displaying a separate standard MFA challenge.

#### Evidence

![Stronger Authentication Required](screenshots/22-sam-stronger-authentication-required.png)

---

### Test Case 3 — Targeted User with FIDO2 Passkey

| Parameter | Value |
|---|---|
| Test ID | TC-003 |
| User | Sam Lee |
| Security Group | IT Admins |
| Target Resource | Azure Portal |
| Authentication Method | FIDO2 Passkey |
| Custom Policy Scope | Included |
| Expected Result | Authentication strength satisfied |
| Observed Result | [Insert observed result] |

#### Test Objective

Verify that an approved phishing-resistant authentication method satisfies the custom Conditional Access policy.

#### Test Procedure

1. Continue the authentication flow or initiate a new session.
2. Select the registered FIDO2 passkey.
3. Complete the required verification.
4. Observe the resulting authentication outcome.
5. Review the associated sign-in event.

#### Expected Behavior

The registered FIDO2 passkey should satisfy the phishing-resistant authentication strength.

Successful authentication does not independently grant permission to manage Azure resources.

Resource authorization remains subject to applicable Azure RBAC assignments.

#### Evidence

![Sam Passkey Authentication](screenshots/23-sam-passkey-authentication.png)

![Sam Authentication Result](screenshots/24-sam-authentication-result.png)

---

### Test Case 4 — Unassigned Control User

| Parameter | Value |
|---|---|
| Test ID | TC-004 |
| User | Alex Johnson |
| Security Group | None of the custom groups |
| Target Resource | Azure Portal |
| Authentication Method | Standard MFA |
| Custom Policy Scope | Not included |
| Expected Result | Custom policy not applied |
| Observed Result | [Insert observed result or Not tested] |

#### Test Objective

Provide an additional control identity to verify that the custom policy does not apply to users outside the targeted security group.

This test is optional and can be performed to strengthen the policy validation process.

---

### Authentication Test Matrix

| Test ID | User | Authentication Method | Expected Result | Observed Result |
|---|---|---|---|---|
| TC-001 | Jordan Rivera | Standard MFA | Authentication permitted | Pending evidence |
| TC-002 | Sam Lee | Standard MFA only | Stronger authentication required | Pending evidence |
| TC-003 | Sam Lee | FIDO2 Passkey | Authentication strength satisfied | Pending evidence |
| TC-004 | Alex Johnson | Standard MFA | Custom policy not applied | Optional test |

Actual test results should be documented using observed authentication behavior and corresponding sign-in log evidence.

---

## 11. Analyze Authentication and Conditional Access Logs

Microsoft Entra ID sign-in logs provide the primary source of evidence for validating authentication method usage and Conditional Access policy enforcement.

Rather than relying exclusively on visible authentication prompts, the investigation focuses on individual policy evaluation results and authentication details.

### Log Navigation

```text
Microsoft Entra Admin Center
└── Entra ID
    └── Monitoring & health
        └── Sign-in logs
```

### Authentication Fields Reviewed

| Field | Security Relevance |
|---|---|
| User Principal Name | Identifies the authenticating identity |
| Application | Identifies the requested application |
| Resource | Identifies the protected resource |
| IP Address | Provides network origin information |
| Sign-in Status | Indicates authentication outcome |
| Authentication Requirement | Identifies applicable authentication requirements |
| Authentication Method | Identifies the authentication method used |
| Authentication Details | Provides authentication step results |
| Conditional Access Status | Indicates overall policy evaluation |
| Conditional Access Policy | Displays individual policy evaluation results |
| Device Information | Provides device-related context |
| Timestamp | Establishes an authentication timeline |

### Sam Lee — Targeted Policy Investigation

The authentication events associated with Sam Lee are reviewed to determine whether the stronger authentication policy was evaluated and satisfied.

Expected evidence includes:

- The custom Conditional Access policy appearing in the evaluation.
- The phishing-resistant authentication strength being required.
- Authentication details identifying the approved authentication method or applicable authentication claim.
- A successful policy result after the authentication requirement is satisfied.

#### Expected Authentication Evidence

| Field | Expected Value |
|---|---|
| User | Sam Lee |
| Group | IT Admins |
| Authentication Method | FIDO2 Passkey or applicable approved claim |
| Custom Policy | CA001 - Require Phishing-Resistant MFA for IT Admins |
| Policy Scope | Included |
| Policy Result | Success after satisfying requirements |

#### Investigation Evidence

**Sam Lee Sign-in Event**

![Sam Sign-in Logs](screenshots/25-sam-sign-in-logs.png)

**Sam Lee Authentication Details**

![Sam Authentication Details](screenshots/26-sam-authentication-details.png)

**Sam Lee Conditional Access Evaluation**

![Sam Policy Evaluation](screenshots/27-sam-policy-evaluation.png)

---

### Jordan Rivera — Non-Targeted Policy Investigation

The authentication events associated with Jordan Rivera are reviewed to determine whether the custom phishing-resistant MFA policy correctly remained outside the user's authentication requirements.

Expected evidence includes:

- Standard MFA authentication where applicable.
- The custom Conditional Access policy displaying a Not applied result.
- No additional authentication strength requirement originating from the custom policy.

#### Expected Authentication Evidence

| Field | Expected Value |
|---|---|
| User | Jordan Rivera |
| Group | Marketing Team |
| Authentication Method | Standard MFA |
| Custom Policy | CA001 - Require Phishing-Resistant MFA for IT Admins |
| Policy Scope | Not included |
| Policy Result | Not applied |

#### Investigation Evidence

**Jordan Rivera Sign-in Event**

![Jordan Sign-in Logs](screenshots/28-jordan-sign-in-logs.png)

**Jordan Rivera Authentication Details**

![Jordan Authentication Details](screenshots/29-jordan-authentication-details.png)

**Jordan Rivera Conditional Access Evaluation**

![Jordan Policy Evaluation](screenshots/30-jordan-policy-evaluation.png)

---

### Comparative Authentication Analysis

| Security Control | Sam Lee | Jordan Rivera |
|---|---|---|
| Security Group | IT Admins | Marketing Team |
| Microsoft Mandatory MFA | Applicable | Applicable |
| Custom Conditional Access Policy | Applied | Not applied |
| Additional Authentication Strength | Phishing-resistant MFA | None from custom policy |
| Standard MFA Alone | Insufficient for custom policy | Permitted by custom policy scope |
| FIDO2 Passkey | Selected approved method | Not required by custom policy |
| Expected Custom Policy Result | Success after requirements satisfied | Not applied |

The comparison demonstrates how organizations can introduce differentiated authentication requirements without weakening existing platform security controls.

### Security Operations Relevance

Authentication logs provide valuable telemetry for security monitoring, incident investigation, and access policy auditing.

Security analysts can use these logs to investigate:

- Repeated authentication failures.
- Unexpected authentication methods.
- Conditional Access failures.
- Suspicious sign-in activity.
- Authentication policy misconfigurations.
- Potential account compromise.
- Unauthorized access attempts.
- Unexpected changes in authentication behavior.

This phase demonstrates how identity administration and security monitoring work together to support enterprise security operations.

---

## 12. Assess Cloud Security Posture with Microsoft Defender for Cloud

The final phase focuses on evaluating the security posture of the Azure environment using Microsoft Defender for Cloud.

Microsoft Defender for Cloud provides Cloud Security Posture Management capabilities that help organizations identify security misconfigurations, evaluate cloud resource security, and prioritize remediation activities.

### Security Assessment Navigation

```text
Azure Portal
└── Microsoft Defender for Cloud
    ├── Overview
    ├── Security posture
    └── Recommendations
```

### Secure Score Assessment

The security posture dashboard is reviewed to identify the available Secure Score and applicable security recommendations.

| Metric | Observed Value |
|---|---|
| Defender for Cloud Secure Score | [Insert observed score] |
| Assessment Date | [Insert date] |
| Recommendations Reviewed | [Insert number] |
| Identity-Related Recommendations | [Insert number] |

Defender for Cloud Secure Score reflects the security posture of assessed cloud resources and applicable recommendations.

It should not be interpreted as a comprehensive measurement of Microsoft Entra ID tenant security.

### Assessment Evidence

**Microsoft Defender for Cloud Overview**

![Defender for Cloud Overview](screenshots/31-defender-cloud-overview.png)

**Secure Score Dashboard**

![Secure Score](screenshots/32-secure-score.png)

### Security Recommendation Analysis

Security recommendations are reviewed to understand their severity, potential security impact, and suggested remediation actions.

| Recommendation | Severity | Suggested Remediation |
|---|---|---|
| [Observed recommendation 1] | [Severity] | [Remediation] |
| [Observed recommendation 2] | [Severity] | [Remediation] |
| [Observed recommendation 3] | [Severity] | [Remediation] |

### Identity Security Considerations

The assessment focuses on recommendations associated with:

- Administrative account protection.
- Multi-Factor Authentication.
- Authentication method security.
- Excessive permissions.
- Least-privilege access.
- Identity and access management.
- Cloud resource authorization.

The availability of identity-related recommendations depends on assessed resources, licensing, permissions, and enabled security plans.

Microsoft Entra Identity Secure Score can also be used as a separate identity-focused security assessment.

### Assessment Evidence

**Security Recommendations**

![Security Recommendations](screenshots/33-security-recommendations.png)

**Identity-Related Recommendation**

![Identity Recommendation](screenshots/34-identity-recommendation.png)

---

## 🧪 Testing and Validation

The following validation checklist documents the expected configuration and security controls evaluated throughout the lab.

| Validation Item | Expected Result | Status |
|---|---|---|
| Entra ID tenant | Tenant accessible | Pending evidence |
| P2 trial activation | License available | Pending evidence |
| User provisioning | Three test identities created | Pending evidence |
| IT Admins group | Sam Lee assigned | Pending evidence |
| Marketing Team group | Jordan Rivera assigned | Pending evidence |
| Authentication strengths | Built-in strengths reviewed | Pending evidence |
| Passkey authentication policy | Enabled for targeted users | Pending evidence |
| Passkey registration | Compatible method registered | Pending evidence |
| Conditional Access configuration | Correct group and resource scope | Pending evidence |
| Report-only evaluation | Policy scope validated | Pending evidence |
| Policy enforcement | Policy enabled | Pending evidence |
| Standard user authentication | Standard MFA accepted | Pending evidence |
| Targeted standard MFA test | Stronger authentication required | Pending evidence |
| Passkey authentication | Authentication strength satisfied | Pending evidence |
| Targeted policy evaluation | Success after requirements satisfied | Pending evidence |
| Non-targeted policy evaluation | Not applied | Pending evidence |
| Authentication log analysis | Relevant events reviewed | Pending evidence |
| Security posture assessment | Available Secure Score reviewed | Pending evidence |
| Recommendation analysis | Recommendations documented | Pending evidence |

Detailed authentication results and supporting evidence can be found in the testing documentation.

---

## 🛡️ Zero Trust Security Principles

This project demonstrates several principles associated with the Zero Trust security model.

### Verify Explicitly

Authentication requirements are evaluated based on the user's identity, security group membership, and requested resource.

The custom Conditional Access policy requires stronger identity verification for designated users accessing Azure management resources.

### Use Least-Privilege Access

Security groups provide targeted policy assignments without automatically granting administrative privileges.

Authentication and resource authorization are treated as separate security functions.

### Assume Breach

Phishing-resistant authentication reduces reliance on reusable credentials and conventional MFA methods that may be susceptible to credential phishing.

Authentication telemetry provides visibility into policy enforcement and suspicious authentication activity.

### Defense in Depth

The custom authentication strength policy operates alongside Microsoft's mandatory MFA requirements and other applicable security controls.

Rather than replacing existing protections, the policy introduces an additional security layer for designated identities.

---

## 🚧 Challenges and Solutions

### Challenge 1 — Microsoft Mandatory Azure MFA

#### Problem

The original lab design attempted to demonstrate selective MFA enforcement by requiring MFA for the IT Admins group while leaving the Marketing Team outside the custom policy.

However, Microsoft independently enforces MFA for Azure management resources.

Both targeted and non-targeted users could therefore receive MFA prompts.

#### Solution

The lab was redesigned to enforce phishing-resistant authentication strengths rather than standard MFA alone.

This allowed the IT Admins group to be subject to a stronger authentication requirement while maintaining Microsoft's existing MFA protections for all applicable users.

#### Key Takeaway

Security policies must be designed with consideration for existing platform-level security requirements.

Custom controls should complement existing protections rather than attempt to bypass them.

---

### Challenge 2 — Authentication Method Availability

#### Problem

A phishing-resistant authentication policy cannot be successfully satisfied unless the targeted user has access to a compatible authentication method.

#### Solution

The implementation was designed to enable FIDO2 passkey authentication and register a compatible passkey before enforcing the stronger Conditional Access requirement.

#### Key Takeaway

Authentication method readiness must be validated before deploying restrictive authentication policies.

---

### Challenge 3 — Administrative Account Lockout

#### Problem

Incorrectly scoped Conditional Access policies can prevent legitimate users or administrators from authenticating.

#### Solution

The deployment strategy incorporates:

- A dedicated pilot security group.
- Controlled test identities.
- Report-only policy evaluation.
- Authentication method registration before enforcement.
- Protection of primary administrator and emergency access accounts.

#### Key Takeaway

Identity security controls should be evaluated through controlled deployment before broader enforcement.

---

### Challenge 4 — Authentication Prompt Variability

#### Problem

Authentication prompts can vary depending on registered authentication methods, browser sessions, existing authentication claims, and other applicable security policies.

#### Solution

Microsoft Entra ID sign-in logs serve as the primary validation mechanism.

Individual Conditional Access policy results and authentication details provide stronger evidence than the presence or absence of a visible authentication prompt.

#### Key Takeaway

Security control validation should rely on observable telemetry and policy evaluation results.

---

## 🔧 Troubleshooting

| Issue | Possible Cause | Resolution |
|---|---|---|
| Conditional Access unavailable | Insufficient licensing | Verify license eligibility and assignment |
| Passkey option unavailable | Authentication method policy or device incompatibility | Review passkey configuration and supported devices |
| Passkey registration unsuccessful | Unsupported registration configuration | Review authentication method requirements |
| Policy not applied | Incorrect user or resource scope | Verify group membership and resource assignments |
| Standard MFA appears sufficient | Policy disabled, out of scope, or requirement already satisfied | Review individual policy results and authentication details |
| User cannot satisfy authentication strength | No compatible method registered | Review authentication method readiness through an authorized administrator |
| Report-only policy does not enforce MFA | Expected report-only behavior | Review evaluation results before enabling enforcement |
| Non-targeted user receives MFA prompt | Mandatory Azure MFA or another policy | Review applicable authentication controls |
| Sign-in event unavailable | Log ingestion delay or incorrect filters | Verify filters and allow time for ingestion |
| Azure resources unavailable after sign-in | Missing Azure RBAC permissions | Review authorization independently of authentication |
| Secure Score unavailable | Insufficient assessed resources or permissions | Review assessment coverage and subscription permissions |

---

## 📚 What I Learned

This project strengthened my understanding of enterprise identity security and cloud-based access management.

Key learning outcomes include:

- How Microsoft Entra ID centralizes identity administration.
- How organizational attributes differ from administrative permissions.
- How security groups simplify identity policy management.
- How Conditional Access evaluates authentication requests.
- How authentication strengths restrict acceptable authentication methods.
- How phishing-resistant MFA differs from conventional MFA.
- How FIDO2 passkeys use public-key cryptography.
- How Microsoft-managed security requirements interact with custom policies.
- How report-only mode supports controlled policy deployment.
- How authentication telemetry provides evidence of security control enforcement.
- How authentication differs from resource authorization.
- How Zero Trust principles apply to identity security.
- How cloud security posture assessments support remediation planning.

One of the most important concepts reinforced by this project is that MFA methods do not all provide the same level of protection.

Organizations can strengthen identity security by requiring authentication methods appropriate to the sensitivity of the resources being accessed.

The project also demonstrates the importance of adapting a security implementation when existing platform requirements affect the original design.

---

## 📈 Future Improvements

Potential enhancements include:

- Implementing risk-based Conditional Access policies.
- Exploring Microsoft Entra ID Protection.
- Configuring Privileged Identity Management (PIM).
- Implementing just-in-time administrative access.
- Configuring dynamic security groups.
- Implementing periodic access reviews.
- Expanding phishing-resistant authentication to additional users.
- Evaluating Windows Hello for Business.
- Implementing device compliance requirements.
- Configuring stricter session controls for administrative identities.
- Implementing least-privilege Azure RBAC assignments.
- Integrating Entra ID sign-in logs with Microsoft Sentinel.
- Developing KQL queries for suspicious authentication activity.
- Creating identity security monitoring dashboards.
- Automating user provisioning using Microsoft Graph PowerShell.
- Implementing identity security incident response workflows.
- Evaluating Microsoft Entra Identity Secure Score.

---

## 📁 Repository Structure

```text
entra-id-conditional-access-zero-trust/
│
├── README.md
│
├── architecture/
│   ├── identity-architecture.png
│   ├── authentication-flow.png
│   └── conditional-access-decision-flow.png
│
├── configuration/
│   ├── user-directory.csv
│   ├── security-groups.csv
│   ├── conditional-access-policy.json
│   ├── authentication-method-policy.json
│   └── authentication-strengths.md
│
├── documentation/
│   ├── architecture.md
│   ├── identity-management.md
│   ├── conditional-access-policy.md
│   ├── phishing-resistant-authentication.md
│   ├── passkey-configuration.md
│   ├── policy-deployment-strategy.md
│   ├── testing-results.md
│   ├── sign-in-log-analysis.md
│   ├── security-posture-assessment.md
│   ├── zero-trust-analysis.md
│   ├── troubleshooting.md
│   └── lab-cleanup.md
│
├── evidence/
│   ├── sanitized-sign-in-logs.csv
│   ├── authentication-test-matrix.csv
│   ├── conditional-access-results.csv
│   └── security-recommendations.csv
│
├── demonstration/
│   ├── demonstration-guide.md
│   └── demonstration-script.md
│
├── screenshots/
│   ├── 01-entra-admin-center.png
│   ├── 02-entra-id-p2-license.png
│   ├── 03-user-directory.png
│   ├── 04-user-profile.png
│   ├── 05-security-groups.png
│   ├── 06-it-admins-members.png
│   ├── 07-marketing-team-members.png
│   ├── 08-authentication-strengths.png
│   ├── 09-phishing-resistant-mfa.png
│   ├── 10-passkey-authentication-policy.png
│   ├── 11-passkey-target-group.png
│   ├── 12-passkey-registration.png
│   ├── 13-registered-passkey.png
│   ├── 14-conditional-access-policy.png
│   ├── 15-policy-user-assignments.png
│   ├── 16-target-resources.png
│   ├── 17-authentication-strength-grant.png
│   ├── 18-report-only-policy.png
│   ├── 19-report-only-results.png
│   ├── 20-enabled-policy.png
│   ├── 21-jordan-standard-mfa.png
│   ├── 22-sam-stronger-authentication-required.png
│   ├── 23-sam-passkey-authentication.png
│   ├── 24-sam-authentication-result.png
│   ├── 25-sam-sign-in-logs.png
│   ├── 26-sam-authentication-details.png
│   ├── 27-sam-policy-evaluation.png
│   ├── 28-jordan-sign-in-logs.png
│   ├── 29-jordan-authentication-details.png
│   ├── 30-jordan-policy-evaluation.png
│   ├── 31-defender-cloud-overview.png
│   ├── 32-secure-score.png
│   ├── 33-security-recommendations.png
│   ├── 34-identity-recommendation.png
│   └── demo-thumbnail.png
│
├── .gitignore
└── LICENSE
```

---

## 🎥 Project Demonstration Workflow

The project can be demonstrated through the following workflow:

1. Introduce the identity security business scenario.
2. Explain the lab architecture.
3. Display the provisioned Microsoft Entra ID users.
4. Verify security group memberships.
5. Explain Microsoft's mandatory Azure MFA requirements.
6. Describe the limitation of the original authentication policy.
7. Display the available authentication strengths.
8. Review the FIDO2 passkey authentication method policy.
9. Verify the targeted user's registered authentication method.
10. Display the custom Conditional Access policy.
11. Review the phishing-resistant MFA grant control.
12. Explain the report-only deployment strategy.
13. Demonstrate standard MFA authentication using Jordan Rivera.
14. Demonstrate the stronger authentication requirement for Sam Lee.
15. Demonstrate successful authentication using an approved passkey.
16. Compare the individual Conditional Access policy results.
17. Review authentication details in the sign-in logs.
18. Display the Defender for Cloud security posture assessment.
19. Discuss security recommendations and future improvements.

The demonstration emphasizes authentication strength enforcement, policy validation, and evidence-based security analysis.

---

## 🧹 Lab Cleanup

After completing the lab, unused identities, policies, authentication methods, and cloud resources should be reviewed.

The cleanup process includes:

- Reviewing custom Conditional Access policies.
- Removing unused lab-specific policies when appropriate.
- Removing test authentication methods.
- Removing unused test identities.
- Removing unused security groups.
- Reviewing active Microsoft Entra ID licenses.
- Reviewing trial subscriptions and expiration dates.
- Reviewing enabled Defender for Cloud plans.
- Checking Azure Cost Management for unexpected charges.
- Retaining sanitized documentation and authentication evidence.

Existing security protections should remain intact during cleanup.

---

## 🔒 Security and Privacy Notice

This project was designed for a controlled cloud lab environment using test identities.

All publicly shared screenshots, configuration files, and authentication logs should be sanitized before publication.

The following information is excluded from publicly shared evidence:

- Passwords and temporary credentials.
- Authentication verification codes.
- Passkey registration QR codes.
- Authentication tokens.
- Private authentication credentials.
- Personal email addresses.
- Personal phone numbers.
- Public IP addresses.
- Unnecessary tenant identifiers.
- Subscription identifiers.
- Billing and payment information.

This project is intended for educational purposes and demonstrates defensive identity security administration.

---

## 📖 References

- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/)
- [Conditional Access Overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview)
- [Mandatory Azure MFA](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-mandatory-multifactor-authentication)
- [Authentication Strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strength-how-it-works)
- [Require Phishing-Resistant MFA](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-admin-phish-resistant-mfa)
- [Phishing-Resistant Passwordless Authentication](https://learn.microsoft.com/en-us/entra/identity/authentication/how-to-deploy-phishing-resistant-passwordless-authentication)
- [Conditional Access Report-Only Mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only)
- [Microsoft Entra Sign-in Logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins)
- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- [Azure Role-Based Access Control](https://learn.microsoft.com/en-us/azure/role-based-access-control/overview)
- [Microsoft Entra Identity Secure Score](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-identity-secure-score)
- [Microsoft Zero Trust Guidance](https://learn.microsoft.com/en-us/security/zero-trust/)

---

## 🏁 Conclusion

This project demonstrates the design and implementation of an enterprise-style identity security environment using Microsoft Entra ID.

By combining centralized identity management, department-based security groups, Conditional Access, authentication strengths, and phishing-resistant authentication, the lab illustrates how organizations can enforce differentiated security requirements based on organizational responsibilities.

The revised implementation addresses the limitations of standard MFA enforcement by introducing a stronger authentication requirement that operates alongside Microsoft's existing mandatory MFA protections.

Authentication testing and sign-in log analysis provide a framework for validating policy enforcement and investigating authentication behavior.

The project also incorporates cloud security posture assessment to demonstrate the relationship between identity security, security monitoring, and remediation planning.

These capabilities are directly relevant to cybersecurity analysts, SOC analysts, IAM analysts, cloud security professionals, security engineers, and IT administrators.
