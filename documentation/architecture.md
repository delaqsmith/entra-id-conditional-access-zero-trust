
# 🏗️ Identity Security Architecture

## 1. Overview

This document describes the technical architecture of an enterprise-style identity and access management environment designed using Microsoft Entra ID.

The architecture implements group-based Conditional Access, authentication strengths, phishing-resistant multifactor authentication (MFA), and centralized authentication monitoring.

The primary objective is to enforce differentiated authentication requirements based on organizational responsibilities while maintaining Microsoft's mandatory MFA protections for Azure management resources.

---

## 2. Architecture Objectives

The architecture was designed to support the following objectives:

- Centralize identity and authentication management.
- Organize users into department-based security groups.
- Enforce stronger authentication requirements for designated IT personnel.
- Implement phishing-resistant authentication using FIDO2 passkeys.
- Maintain existing mandatory MFA protections.
- Validate security controls through authentication telemetry.
- Support controlled security policy deployment.
- Incorporate Zero Trust identity security principles.

---

## 3. High-Level Architecture

<p align="center">
  <img src="../architecture/identity-architecture.png"
       alt="Microsoft Entra ID Identity Architecture"
       width="1000">
</p>

<p align="center">
  <em>Figure 1: High-level identity security architecture.</em>
</p>

The architecture consists of six primary components:

1. Microsoft Entra ID tenant
2. Cloud-based user identities
3. Department-based security groups
4. Authentication methods and strengths
5. Conditional Access policies
6. Monitoring and security posture management

Microsoft Entra ID serves as the centralized identity provider responsible for evaluating authentication requests and enforcing applicable security policies.

---

## 4. Architecture Components

| Component | Technology | Responsibility |
|---|---|---|
| Identity Provider | Microsoft Entra ID | Centralized identity and authentication management |
| User Directory | Entra ID Users | Stores and manages cloud-based identities |
| Security Groups | Entra ID Security Groups | Organizes users for group-based policy assignments |
| Policy Engine | Conditional Access | Evaluates authentication requests and enforces access requirements |
| Authentication Strengths | Microsoft Entra ID | Defines acceptable authentication method combinations |
| Strong Authentication | FIDO2 Passkeys | Provides phishing-resistant authentication |
| Standard Authentication | Microsoft Authenticator | Provides conventional MFA verification |
| Protected Resources | Azure Management Resources | Represents the target resources of the custom policy |
| Authentication Monitoring | Entra ID Sign-in Logs | Records authentication activity and policy evaluations |

---

## 5. Logical Architecture

```mermaid
flowchart TD
    A[Microsoft Entra ID Tenant]

    A --> B[User Directory]
    A --> C[Authentication Methods]
    A --> D[Conditional Access]

    B --> E[Alex Johnson]
    B --> F[Sam Lee]
    B --> G[Jordan Rivera]

    F --> H[IT Admins]
    G --> I[Marketing Team]

    H --> J[CA001 - Phishing-Resistant MFA]
    I --> K[Outside CA001 Scope]
    E --> K

    D --> J

    C --> L[FIDO2 Passkeys]
    C --> M[Standard MFA Methods]

    L --> J
    M --> K

    J --> N[Azure Management Authentication]
    K --> N

    N --> O[Entra ID Sign-in Logs]

```

The logical architecture separates identity provisioning, policy assignment, authentication methods, and security monitoring into distinct functional components.

---

## 6. Identity Directory Design

The Microsoft Entra ID tenant contains three fictional test identities representing different organizational responsibilities.

### 6.1 User Inventory

| Display Name | Username | Organizational Role | Group Membership |
|---|---|---|---|
| Alex Johnson | alex | Standard User | Outside both custom groups |
| Sam Lee | sam | IT Admin | IT Admins |
| Jordan Rivera | jordan | Marketing | Marketing Team |

All identities are cloud-based accounts provisioned within the Microsoft Entra ID tenant.

### 6.2 Identity Design Considerations

The user directory was designed to demonstrate:

- Centralized user provisioning.
- Department-based identity organization.
- Group-based security policy assignments.
- Separation of authentication requirements.
- Comparative authentication testing.

Organizational job titles do not automatically grant Microsoft Entra administrative roles or Azure resource permissions.

Administrative privileges must be assigned separately through appropriate directory roles or Azure role-based access control (RBAC).

---

## 7. Security Group Architecture

Security groups provide the logical boundary for assigning authentication policies.

| Group Name | Group Type | Membership Type | Members | Purpose |
|---|---|---|---|---|
| IT Admins | Security | Assigned | Sam Lee | Target stronger authentication requirements |
| Marketing Team | Security | Assigned | Jordan Rivera | Provide a comparison group |

### 7.1 Group Membership Model

```mermaid
flowchart TD
    A[Microsoft Entra ID]

    A --> B[IT Admins]
    A --> C[Marketing Team]
    A --> D[Outside Custom Groups]

    B --> E[Sam Lee]
    C --> F[Jordan Rivera]
    D --> G[Alex Johnson]

    B --> H[Phishing-Resistant MFA Policy]
    C --> I[Existing Authentication Requirements]
    D --> I
```

### 7.2 Design Rationale

Group-based policy assignment was selected instead of individual user assignments because it provides:

- Improved scalability.
- Centralized policy administration.
- Consistent authentication requirements.
- Simplified employee onboarding and offboarding.
- Reduced administrative overhead.
- Easier policy scope management.

Additional users can inherit the custom authentication requirement by becoming members of the appropriate security group.

---

## 8. Authentication Architecture

The authentication architecture distinguishes between standard MFA and phishing-resistant MFA.

Microsoft's mandatory Azure MFA requirement establishes a baseline authentication protection for Azure management resources.

The custom Conditional Access policy introduces an additional authentication strength requirement for members of the IT Admins group.

### 8.1 Authentication Strength Comparison

| Authentication Method | MFA | Passwordless | Phishing-Resistant |
|---|---|---|---|
| Password + SMS verification | Yes | No | No |
| Password + Authenticator push | Yes | No | No |
| Password + Authenticator verification code | Yes | No | No |
| Microsoft Authenticator phone sign-in | Yes | Yes | No |
| FIDO2 passkey | Yes | Yes | Yes |
| Windows Hello for Business | Yes | Yes | Yes |
| Multifactor certificate-based authentication | Yes | Yes | Yes |

Authentication method availability depends on tenant configuration, user registration, licensing, and device compatibility.

### 8.2 Authentication Method Policy

The FIDO2 authentication method policy is intended to enable eligible IT Admins group members to register and use approved passkeys.

| Configuration | Intended Value |
|---|---|
| Authentication method | Passkey (FIDO2) |
| Policy state | Enabled |
| Target group | IT Admins |
| Authentication method type | Phishing-resistant |
| Selected implementation | FIDO2 passkey |
| Registration requirement | Compatible authenticator and device |

The authentication method policy controls which users are eligible to register and use the authentication method.

Conditional Access determines when an acceptable authentication strength must be satisfied.

These controls operate together but serve different purposes.

---

## 9. Authentication Flow

<p align="center">
  <img src="../architecture/authentication-flow.png"
       alt="Microsoft Entra ID Authentication Flow"
       width="1000">
</p>

<p align="center">
  <em>Figure 2: Differentiated authentication requirements based on security group membership.</em>
</p>

### 9.1 IT Admin Authentication Flow

The intended authentication sequence for Sam Lee is:

1. Sam initiates an Azure management sign-in.
2. Microsoft Entra ID identifies the user.
3. Applicable Conditional Access policies are evaluated.
4. Sam's IT Admins group membership places the sign-in within the scope of CA001.
5. The phishing-resistant authentication strength is required.
6. Sam satisfies the requirement using an approved phishing-resistant method.
7. Authentication succeeds if all applicable requirements are satisfied.
8. Resource authorization is evaluated separately.
9. Authentication activity is recorded in the sign-in logs.

### 9.2 Marketing Authentication Flow

The intended authentication sequence for Jordan Rivera is:

1. Jordan initiates an Azure management sign-in.
2. Microsoft Entra ID identifies the user.
3. Applicable Conditional Access policies are evaluated.
4. Jordan is determined to be outside the scope of CA001.
5. Existing mandatory MFA requirements remain applicable.
6. Jordan satisfies applicable authentication requirements using an approved standard MFA method.
7. Authentication succeeds if all applicable requirements are satisfied.
8. Resource authorization is evaluated separately.
9. Authentication activity is recorded in the sign-in logs.

### 9.3 Authentication Comparison

| Security Requirement | IT Admins | Marketing Team |
|---|---|---|
| Mandatory Azure MFA | Required | Required |
| Custom Conditional Access policy | Applicable | Not applicable |
| Phishing-resistant MFA | Required by CA001 | Not required by CA001 |
| Standard MFA alone | Insufficient for CA001 | Potentially sufficient |
| FIDO2 passkey | Selected implementation | Not required by CA001 |
| Authentication logging | Enabled | Enabled |

Users outside CA001 remain subject to all other applicable authentication and access policies.

---

## 10. Conditional Access Architecture

### 10.1 Policy Configuration

| Setting | Configuration |
|---|---|
| Policy Name | CA001 - Require Phishing-Resistant MFA for IT Admins |
| Identity Scope | IT Admins security group |
| Target Resource | Windows Azure Service Management API |
| Grant Control | Grant access |
| Authentication Requirement | Require authentication strength |
| Authentication Strength | Phishing-resistant MFA |
| Additional Conditions | None configured |
| Initial Deployment State | Report-only |
| Intended Final State | On, following successful validation |

### 10.2 Conditional Access Decision Flow

<p align="center">
  <img src="../architecture/conditional-access-decision-flow.png"
       alt="Conditional Access Decision Flow"
       width="1000">
</p>

<p align="center">
  <em>Figure 3: Group-based Conditional Access decision process.</em>
</p>

The Conditional Access engine evaluates the identity, target resource, policy assignments, and applicable authentication requirements before determining whether the authentication request satisfies the configured controls.

### 10.3 Detailed Decision Logic

```mermaid
flowchart TD
    A[User Initiates Sign-in] --> B[Microsoft Entra ID]

    B --> C[Evaluate Applicable Policies]

    C --> D{Azure Management Resource?}

    D -->|No| E[CA001 Not Applicable]
    D -->|Yes| F{Member of IT Admins?}

    F -->|No| G[CA001 Not Applied]
    F -->|Yes| H[Require Phishing-Resistant MFA]

    H --> I{Authentication Strength Satisfied?}

    I -->|No| J[Additional Authentication Required]
    J --> K{Requirement Successfully Satisfied?}

    K -->|No| L[Authentication Not Granted]
    K -->|Yes| M[Evaluate Remaining Requirements]

    I -->|Yes| M
    G --> M
    E --> M

    M --> N{All Applicable Requirements Satisfied?}

    N -->|No| L
    N -->|Yes| O[Authentication Successful]

    O --> P[Evaluate Resource Authorization]

    P --> Q{Required Permissions Assigned?}

    Q -->|Yes| R[Resource Access Granted]
    Q -->|No| S[Resource Access Denied]

    R --> T[Record Authentication Activity]
    S --> T
    L --> T
```

This diagram represents the intended enforcement logic when CA001 is enabled.

Report-only mode evaluates the policy without enforcing its grant requirements.

---

## 11. Policy Deployment Architecture

A staged deployment strategy was selected to reduce the risk of unintended account lockouts.

```mermaid
flowchart TD
    A[Define Security Requirements]
    A --> B[Configure Authentication Methods]
    B --> C[Register Test Authentication Methods]
    C --> D[Create Conditional Access Policy]
    D --> E[Enable Report-Only Mode]
    E --> F[Generate Test Authentication Events]
    F --> G[Review Policy Evaluation]
    G --> H{Authentication Readiness Confirmed?}

    H -->|No| I[Troubleshoot Configuration]
    I --> C

    H -->|Yes| J[Enable Policy]
    J --> K[Perform Controlled Authentication Tests]
    K --> L[Review Sign-in Logs]
    L --> M[Document Validation Results]
```

### 11.1 Deployment Phases

| Phase | Description |
|---|---|
| Design | Define identities, groups, resources, and authentication requirements |
| Configuration | Configure authentication methods and Conditional Access |
| Readiness | Verify compatible authentication method registration |
| Evaluation | Review report-only policy results |
| Enforcement | Enable the policy after readiness is confirmed |
| Validation | Perform controlled authentication tests |
| Monitoring | Investigate authentication events and policy outcomes |
| Documentation | Record observed results and implementation limitations |

### 11.2 Lockout Prevention

The architecture incorporates the following deployment safeguards:

- Restrict initial policy scope to designated test identities.
- Maintain an authorized administrative account outside the test policy scope.
- Verify authentication method readiness before enforcement.
- Evaluate policy behavior using report-only mode.
- Review authentication logs before expanding policy assignments.
- Maintain an authorized recovery and rollback procedure.

Production environments should additionally incorporate appropriately governed emergency access accounts.

---

## 12. Monitoring and Logging Architecture

Microsoft Entra ID sign-in logs provide the primary source of authentication telemetry.

```mermaid
flowchart LR
    A[User Authentication Request]
    A --> B[Microsoft Entra ID]
    B --> C[Conditional Access Evaluation]
    C --> D[Authentication Outcome]
    D --> E[Entra ID Sign-in Logs]
    E --> F[Authentication Details]
    E --> G[Conditional Access Results]
    E --> H[Device and Client Information]
    F --> I[Security Analysis]
    G --> I
    H --> I
    I --> J[Validation and Investigation Report]
```

### 12.1 Authentication Telemetry

| Telemetry Field | Security Purpose |
|---|---|
| User principal name | Identifies the authenticating account |
| Sign-in timestamp | Establishes an event timeline |
| Application | Identifies the application involved |
| Resource | Identifies the requested resource |
| Authentication method | Identifies the authentication mechanism |
| Authentication requirement | Provides authentication requirement context |
| Authentication result | Indicates the outcome of authentication |
| Conditional Access status | Indicates overall Conditional Access evaluation |
| Individual policy result | Identifies whether a specific policy applied |
| Client application | Provides client context |
| Browser | Supports compatibility troubleshooting |
| Operating system | Provides device context |
| IP address | Provides network context |
| Correlation ID | Supports event correlation and troubleshooting |

### 12.2 Security Validation

Authentication telemetry is reviewed to determine:

- Whether CA001 applied to the intended test identity.
- Whether non-targeted identities remained outside the policy scope.
- Whether the required authentication strength was satisfied.
- Which authentication method or existing authentication claim was used.
- Whether authentication succeeded or failed.
- Whether device or browser limitations affected authentication.
- Whether additional security policies influenced the outcome.

Individual policy results are evaluated rather than relying exclusively on the overall Conditional Access status.

The presence or absence of a visible MFA prompt alone is not sufficient evidence of policy enforcement.

---

## 13. Cloud Security Posture Architecture

Microsoft Defender for Cloud provides an additional security assessment layer for the Azure environment.

```mermaid
flowchart LR
    A[Azure Environment]
    A --> B[Microsoft Defender for Cloud]
    B --> C[Security Posture Assessment]
    C --> D[Secure Score]
    C --> E[Security Recommendations]
    D --> F[Security Improvement Planning]
    E --> F
```

The security posture assessment focuses on:

- Identifying security misconfigurations.
- Reviewing available security recommendations.
- Evaluating the environment's Secure Score.
- Understanding remediation priorities.
- Identifying opportunities to improve cloud security.

Microsoft Entra Identity Secure Score may also be reviewed as a complementary identity-specific assessment.

Defender for Cloud Secure Score and Microsoft Entra Identity Secure Score are separate security posture measurements.

---

## 14. Security Control Mapping

| Security Control | Implementation | Security Objective |
|---|---|---|
| Centralized identity management | Microsoft Entra ID | Consistent identity governance |
| Group-based policy assignment | Security groups | Scalable policy administration |
| Mandatory MFA | Microsoft Azure authentication requirements | Baseline authentication protection |
| Authentication strength enforcement | Conditional Access | Stronger authentication assurance |
| Phishing-resistant authentication | FIDO2 passkeys | Reduce phishing-related authentication risks |
| Resource-specific policy targeting | Azure management resource assignment | Limit policy scope |
| Controlled deployment | Report-only mode | Reduce deployment risk |
| Authentication monitoring | Entra ID sign-in logs | Improve security visibility |
| Policy validation | Individual policy evaluation | Verify security control effectiveness |
| Least privilege | Separate role and permission assignments | Prevent unnecessary privilege assignment |

---

## 15. Zero Trust Architecture Alignment

The architecture incorporates the three foundational Zero Trust principles.

### 15.1 Verify Explicitly

Authentication requests are evaluated using identity information, group membership, target resources, and applicable authentication requirements.

Designated IT personnel are required to satisfy a stronger authentication strength.

### 15.2 Use Least Privilege Access

Security policies are scoped to the identities and resources that require them.

Authentication requirements remain separate from administrative roles and resource permissions.

The IT Admins security group does not automatically grant elevated administrative privileges.

### 15.3 Assume Breach

Phishing-resistant authentication is intended to reduce exposure to credential-based phishing threats.

Authentication telemetry provides visibility into sign-in activity, authentication failures, and security policy evaluations.

These capabilities support security investigations and continuous control validation.

---

## 16. Architecture Design Decisions

| Design Decision | Rationale |
|---|---|
| Cloud-based identity directory | Avoids unnecessary on-premises infrastructure |
| Assigned security groups | Provides predictable membership for controlled testing |
| Group-based Conditional Access | Supports scalable authentication policy assignments |
| Authentication strengths | Differentiates authentication assurance rather than MFA presence |
| FIDO2 passkeys | Provides phishing-resistant authentication |
| Azure management resource targeting | Establishes a clearly defined protected resource scope |
| Report-only deployment | Allows evaluation before enforcement |
| Separate test identities | Enables comparative authentication testing |
| Sign-in log validation | Provides evidence beyond visible authentication prompts |

### 16.1 Original Architecture Limitation

The original architecture attempted to demonstrate selective MFA enforcement through a Conditional Access policy targeting the IT Admins group.

However, Microsoft independently requires MFA for Azure management resources.

As a result, both targeted and non-targeted users could encounter MFA requirements, preventing a reliable MFA-versus-no-MFA comparison.

### 16.2 Revised Architecture

The architecture was redesigned to differentiate authentication strength instead of the presence of MFA.

| Design | IT Admins | Marketing Team |
|---|---|---|
| Original intended design | MFA required | No custom MFA requirement |
| Platform behavior | Mandatory MFA | Mandatory MFA |
| Revised design | Phishing-resistant MFA | Standard MFA permitted, subject to other policies |

This design preserves existing platform security requirements while introducing an additional authentication control for designated IT personnel.

---

## 17. Trust Boundaries

| Trust Boundary | Description | Associated Control |
|---|---|---|
| User to Identity Provider | Authentication request enters Microsoft Entra ID | Identity verification |
| Identity to Policy Engine | User and resource information are evaluated | Conditional Access |
| Policy Engine to Authentication Method | Required authentication strength is evaluated | Authentication strength enforcement |
| Authenticated Identity to Azure Resource | Resource permissions are evaluated | Azure RBAC |
| Authentication Service to Monitoring | Authentication telemetry becomes available for review | Sign-in logging |

The architecture distinguishes between authentication and authorization.

Successful authentication does not automatically provide access to Azure subscriptions, administrative functions, or protected resources.

---

## 18. Architecture Limitations

This implementation represents a controlled identity security lab rather than a complete production identity environment.

Known limitations include:

- Small number of test identities.
- Manually assigned security group memberships.
- Limited cloud resource inventory.
- No hybrid Active Directory integration.
- No automated identity lifecycle management.
- No device compliance enforcement.
- No dedicated SIEM integration.
- No Privileged Identity Management implementation.
- Dependence on supported passkey devices and browsers.
- Dependence on appropriate Microsoft Entra licensing.
- Authentication prompt variability caused by existing sessions and authentication claims.

### 18.1 Passkey Compatibility

Successful phishing-resistant authentication depends on compatible authenticators, browsers, operating systems, registration settings, and authentication method policies.

A passkey compatibility issue was encountered during implementation.

Until successful authentication is confirmed, live phishing-resistant MFA enforcement should be considered pending validation.

Conditional Access What If simulations and report-only evaluations can provide evidence of correct policy targeting but do not independently prove successful live authentication enforcement.

---

## 19. Architecture Validation

| Validation ID | Validation Objective | Expected Result | Observed Result |
|---|---|---|---|
| AV-001 | Verify user directory | Three test identities exist | Pending documentation |
| AV-002 | Verify IT Admins membership | Sam Lee is a member | Pending documentation |
| AV-003 | Verify Marketing membership | Jordan Rivera is a member | Pending documentation |
| AV-004 | Verify FIDO2 policy targeting | IT Admins is eligible | Pending documentation |
| AV-005 | Verify passkey registration | Compatible passkey registered | Pending validation |
| AV-006 | Verify Conditional Access scope | IT Admins targeted | Pending documentation |
| AV-007 | Verify authentication strength | Phishing-resistant MFA configured | Pending documentation |
| AV-008 | Verify report-only evaluation | Intended policy scope confirmed | Pending validation |
| AV-009 | Verify Sam's authentication | Phishing-resistant requirement satisfied | Pending validation |
| AV-010 | Verify Jordan's authentication | Standard MFA satisfies applicable requirements | Pending validation |
| AV-011 | Verify individual policy results | CA001 applies to Sam and not Jordan | Pending validation |
| AV-012 | Verify authentication telemetry | Relevant sign-in events available | Pending validation |

Expected results represent intended architecture behavior and should not be interpreted as confirmed testing outcomes.

Detailed observed results are maintained in the [Testing Results](testing-results.md) document.

---

## 20. Future Architecture Enhancements

Potential enhancements include:

| Enhancement | Technology | Expected Benefit |
|---|---|---|
| Privileged access management | Microsoft Entra PIM | Just-in-time administrative access |
| Risk-based authentication | Entra ID Protection | Adaptive authentication requirements |
| Device-based Conditional Access | Microsoft Intune | Device compliance enforcement |
| Centralized security monitoring | Microsoft Sentinel | Identity threat detection and investigation |
| Automated incident response | Sentinel and Logic Apps | Automated security workflows |
| Automated identity provisioning | Microsoft Graph | Improved identity lifecycle management |
| Dynamic group membership | Microsoft Entra ID | Attribute-based policy assignment |
| Access reviews | Microsoft Entra ID Governance | Periodic access validation |
| Hybrid identity integration | Microsoft Entra Connect | On-premises identity integration |
| Session controls | Conditional Access | Improved session security |
| Infrastructure as Code | Terraform or Microsoft Graph | Repeatable identity configuration |

---


## 21. Conclusion

This architecture demonstrates the design of a centralized identity security environment using Microsoft Entra ID.

By combining security groups, Conditional Access, authentication strengths, phishing-resistant authentication, and authentication monitoring, the architecture establishes differentiated authentication requirements while preserving existing platform security protections.

The implementation demonstrates how identity security controls can be designed, evaluated, monitored, and adapted to address real-world platform constraints.

Successful live enforcement must be confirmed through documented authentication testing and individual Conditional Access policy evaluation.
