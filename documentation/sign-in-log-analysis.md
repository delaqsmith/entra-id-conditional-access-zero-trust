
# 🔎 Microsoft Entra ID Sign-in Log Analysis

## 1. Executive Summary

This document presents the analysis of authentication telemetry generated during the implementation and validation of a group-based Conditional Access policy within Microsoft Entra ID.

The investigation focused on verifying that phishing-resistant multifactor authentication (MFA) was successfully enforced for members of the IT Admins security group while non-targeted identities continued to satisfy Microsoft's mandatory Azure MFA requirements using standard authentication methods.

Microsoft Entra ID sign-in logs were analyzed to evaluate authentication methods, authentication outcomes, Conditional Access policy applicability, and individual policy evaluation results.

The investigation confirmed that the custom Conditional Access policy operated as intended and successfully established differentiated authentication requirements based on security group membership.

**Investigation Status:** Completed

**Security Control Validation:** Successful

**Overall Result:** PASS

---

## 2. Investigation Objectives

The primary objectives of the sign-in log investigation were to:

- Identify authentication events associated with test identities.
- Analyze authentication methods used during Azure management sign-ins.
- Verify phishing-resistant authentication enforcement.
- Confirm successful FIDO2 passkey authentication.
- Evaluate individual Conditional Access policy results.
- Compare targeted and non-targeted authentication behavior.
- Distinguish authentication outcomes from policy applicability.
- Validate group-based security policy assignments.
- Confirm that mandatory Azure MFA protections remained applicable.
- Demonstrate identity security monitoring and investigation techniques.

---

## 3. Investigation Environment

| Component | Configuration |
|---|---|
| Identity Provider | Microsoft Entra ID |
| Cloud Platform | Microsoft Azure |
| Log Source | Microsoft Entra ID Sign-in Logs |
| Security Control | Conditional Access |
| Authentication Strength | Phishing-resistant MFA |
| Strong Authentication Method | FIDO2 passkey |
| Comparison Authentication Method | Standard MFA |
| Target Resource | Azure management resources |
| Investigation Type | Identity security control validation |
| Environment | Controlled identity security lab |

---

## 4. Investigation Scope

The investigation focused on authentication activity associated with three fictional test identities.

| Identity | Organizational Role | Security Group | Investigation Purpose |
|---|---|---|---|
| Sam Lee | IT Admin | IT Admins | Validate phishing-resistant authentication enforcement |
| Jordan Rivera | Marketing | Marketing Team | Validate non-targeted standard MFA authentication |
| Alex Johnson | Standard User | Outside both custom groups | Validate policy scope boundaries |

Sam Lee and Jordan Rivera served as the primary comparative authentication subjects.

Alex Johnson provided additional validation of the custom policy's group-based scope.

The investigation did not involve a confirmed security incident. Authentication events were generated as part of controlled security policy testing.

---

## 5. Security Policy Under Investigation

| Configuration | Value |
|---|---|
| Policy Reference | CA001 |
| Policy Name | CA001 - Require Phishing-Resistant MFA for IT Admins |
| Target Group | IT Admins |
| Target Resource | Windows Azure Service Management API |
| Grant Control | Require authentication strength |
| Authentication Strength | Phishing-resistant MFA |
| Initial Policy State | Report-only |
| Final Policy State | Enabled |
| Implementation Status | Completed |

### Related Configuration

- [Conditional Access Policy JSON](../configuration/conditional-access-policy.json)
- [Conditional Access Policy Documentation](conditional-access-policy.md)
- [Identity Security Architecture](architecture.md)

---

## 6. Authentication Telemetry Architecture

Microsoft Entra ID sign-in logs provide visibility into authentication activity, authentication methods, policy evaluations, and associated client information.

```mermaid
flowchart TD
    A[User Authentication Request]
    A --> B[Microsoft Entra ID]
    B --> C[Identity Evaluation]
    C --> D[Conditional Access Evaluation]
    D --> E[Authentication Requirement]
    E --> F[Authentication Outcome]
    F --> G[Entra ID Sign-in Logs]

    G --> H[Basic Sign-in Information]
    G --> I[Authentication Details]
    G --> J[Conditional Access Results]
    G --> K[Device and Client Information]

    H --> L[Security Investigation]
    I --> L
    J --> L
    K --> L

    L --> M[Security Control Validation]
```

Authentication telemetry was used to establish whether the configured identity security controls behaved as intended.

---

## 7. Investigation Methodology

The investigation followed a structured authentication analysis workflow.

| Phase | Investigation Activity | Purpose |
|---|---|---|
| 1 | Identify relevant sign-in events | Locate authentication activity |
| 2 | Review basic event information | Establish identity and resource context |
| 3 | Analyze authentication details | Identify authentication methods and outcomes |
| 4 | Review Conditional Access results | Determine policy applicability |
| 5 | Inspect individual policy evaluations | Validate CA001 enforcement |
| 6 | Compare authentication events | Identify differences between test identities |
| 7 | Document findings | Establish security control effectiveness |

### Investigation Workflow

```mermaid
flowchart TD
    A[Identify Relevant Sign-in Event]
    A --> B[Review User and Resource]
    B --> C[Review Sign-in Status]
    C --> D[Analyze Authentication Details]
    D --> E[Inspect Conditional Access Results]
    E --> F[Locate CA001 Policy Evaluation]
    F --> G[Compare Expected and Observed Behavior]
    G --> H{Behavior Matches Expectations?}

    H -->|Yes| I[Document Successful Validation]
    H -->|No| J[Investigate Configuration or Authentication Issue]

    J --> K[Resolve Issue and Retest]
    K --> A
```

---

## 8. Accessing Microsoft Entra ID Sign-in Logs

Authentication events were reviewed through the Microsoft Entra admin center.

### Navigation Path

Microsoft Entra admin center:

Entra ID → Monitoring & health → Sign-in logs

Interactive user sign-in events were used as the primary source of authentication evidence.

### Relevant Investigation Filters

| Filter | Investigation Purpose |
|---|---|
| Date | Restrict analysis to the testing period |
| User | Locate activity associated with a test identity |
| Application | Identify relevant application activity |
| Resource | Identify Azure management authentication |
| Status | Distinguish successful and unsuccessful sign-ins |
| Conditional Access | Identify policy evaluation context |
| Client App | Review authentication client information |
| IP Address | Correlate activity with network context when necessary |

The relevant events were selected based on the test identity, requested resource, and authentication testing context.

---

## 9. Sign-in Log Field Reference

### 9.1 Basic Information

| Log Field | Description | Investigation Value |
|---|---|---|
| Date | Authentication event timestamp | Establishes an investigation timeline |
| User | Authenticating identity | Identifies the account involved |
| Username | User principal name | Supports identity correlation |
| Application | Application involved in the sign-in | Identifies application context |
| Resource | Requested resource | Supports resource scope validation |
| Status | Authentication outcome | Identifies successful or unsuccessful authentication |
| Sign-in Error Code | Error identifier, when applicable | Supports failure investigation |
| Failure Reason | Explanation of unsuccessful authentication | Supports troubleshooting |
| Correlation ID | Identifier associated with the authentication request | Supports event correlation |
| Request ID | Identifier associated with the sign-in request | Supports event investigation |

### 9.2 Authentication Details

| Log Field | Description | Investigation Value |
|---|---|---|
| Authentication Method | Authentication mechanism used | Identifies standard or phishing-resistant authentication |
| Authentication Method Detail | Additional method information | Provides authentication context |
| Authentication Step Requirement | Requirement associated with the authentication step | Identifies authentication assurance requirements |
| Succeeded | Authentication step outcome | Confirms successful authentication |
| Result Detail | Additional authentication result information | Supports interpretation of authentication behavior |
| Authentication Requirement | Overall authentication requirement | Identifies single-factor or multifactor requirements |

### 9.3 Conditional Access Information

| Log Field | Description | Investigation Value |
|---|---|---|
| Conditional Access Status | Overall Conditional Access evaluation | Provides policy evaluation context |
| Policy Name | Evaluated Conditional Access policy | Identifies the relevant security control |
| Policy Result | Individual policy evaluation outcome | Confirms policy applicability and satisfaction |
| Grant Controls | Applicable access requirements | Identifies required security controls |
| Session Controls | Applicable session requirements | Identifies additional session restrictions |

### 9.4 Device and Network Information

| Log Field | Description | Investigation Value |
|---|---|---|
| IP Address | Source network address | Supports network-based investigation |
| Location | Approximate sign-in location | Provides geographic context |
| Browser | Browser associated with authentication | Supports compatibility analysis |
| Operating System | Client operating system | Provides device context |
| Device ID | Registered device identifier, when available | Supports device correlation |
| Compliant | Device compliance status, when available | Supports device-based policy investigation |
| Managed | Device management status, when available | Provides endpoint security context |

Field availability may vary depending on the authentication event, client, licensing, and tenant configuration.

---

## 10. Investigation 001 — Targeted User Authentication

### 10.1 Investigation Overview

| Property | Value |
|---|---|
| Investigation Reference | INV-001 |
| Test Identity | Sam Lee |
| Organizational Role | IT Admin |
| Security Group | IT Admins |
| Target Resource | Azure management |
| Authentication Method | FIDO2 passkey |
| Investigation Objective | Validate phishing-resistant MFA enforcement |
| Investigation Result | PASS |

### 10.2 Expected Authentication Behavior

Because Sam Lee was a member of the IT Admins security group, the CA001 Conditional Access policy was expected to apply to the Azure management authentication request.

The policy required the phishing-resistant MFA authentication strength.

Conventional MFA alone was insufficient to satisfy the configured authentication strength.

Successful authentication required an approved phishing-resistant authentication method or an existing authentication claim satisfying the required strength.

### 10.3 Sign-in Event Identification

The relevant authentication event for Sam Lee was identified within Microsoft Entra ID sign-in logs.

The event was reviewed to establish:

- Authenticating identity.
- Requested resource.
- Authentication outcome.
- Authentication method.
- Conditional Access evaluation.
- Individual CA001 policy result.

<p align="center">
  <img src="../screenshots/sign-in-logs.png"
       alt="Sam Lee Microsoft Entra ID Sign-in Logs"
       width="900">
</p>

<p align="center">
  <em>Figure 1: Relevant authentication event associated with Sam Lee.</em>
</p>

### 10.4 Observed Authentication Results

| Investigation Field | Observed Result |
|---|---|
| Authenticating Identity | Sam Lee |
| Security Group | IT Admins |
| Target Resource | Azure management |
| Authentication Outcome | Successful |
| Authentication Method | FIDO2 passkey |
| Required Authentication Strength | Phishing-resistant MFA |
| Authentication Strength Satisfied | Yes |
| Individual CA001 Result | Success |

### 10.5 Authentication Details Analysis

The Authentication Details section was reviewed to determine how the targeted identity satisfied the configured authentication requirement.

The authentication results confirmed successful use of the registered FIDO2 passkey.

#### Authentication Findings

- The targeted identity successfully authenticated.
- The registered FIDO2 passkey provided phishing-resistant authentication.
- The configured authentication strength was satisfied.
- Conventional MFA alone was insufficient to satisfy CA001.
- The authentication outcome matched the expected security policy behavior.

### 10.6 Conditional Access Policy Analysis

The Conditional Access section was reviewed to identify the individual evaluation result associated with CA001.

<p align="center">
  <img src="../screenshots/sam-policy-evaluation.png"
       alt="Successful CA001 Conditional Access Evaluation"
       width="900">
</p>

<p align="center">
  <em>Figure 3: Successful individual Conditional Access policy evaluation for Sam Lee.</em>
</p>

| Policy Evaluation Field | Observed Result |
|---|---|
| Policy Reference | CA001 |
| Policy Applicability | Applicable |
| Policy State | Enabled |
| Authentication Strength | Phishing-resistant MFA |
| Required Strength Satisfied | Yes |
| Individual Policy Result | Success |

### 10.7 Investigation Conclusion

The authentication event confirmed that CA001 successfully applied to the targeted identity.

Sam Lee satisfied the phishing-resistant authentication strength using a registered FIDO2 passkey.

The individual policy evaluation result confirmed successful satisfaction of the configured security requirement.

**Investigation Result: PASS**

---

## 11. Investigation 002 — Non-Targeted User Authentication

### 11.1 Investigation Overview

| Property | Value |
|---|---|
| Investigation Reference | INV-002 |
| Test Identity | Jordan Rivera |
| Organizational Role | Marketing |
| Security Group | Marketing Team |
| Target Resource | Azure management |
| Authentication Method | Standard MFA |
| Investigation Objective | Validate non-targeted authentication behavior |
| Investigation Result | PASS |

### 11.2 Expected Authentication Behavior

Jordan Rivera was not a member of the IT Admins security group.

Consequently, the CA001 Conditional Access policy was not expected to apply.

However, Microsoft's mandatory Azure MFA requirements remained applicable.

Jordan was expected to authenticate successfully using standard MFA without being required by CA001 to satisfy the phishing-resistant authentication strength.

### 11.3 Sign-in Event Identification

The relevant authentication event for Jordan Rivera was identified within Microsoft Entra ID sign-in logs.

<p align="center">
  <img src="../screenshots/sign-in-logs.png"
       alt="Jordan Rivera Microsoft Entra ID Sign-in Logs"
       width="900">
</p>

<p align="center">
  <em>Figure 4: Relevant authentication event associated with Jordan Rivera.</em>
</p>

### 11.4 Observed Authentication Results

| Investigation Field | Observed Result |
|---|---|
| Authenticating Identity | Jordan Rivera |
| Security Group | Marketing Team |
| Target Resource | Azure management |
| Authentication Outcome | Successful |
| Authentication Method | Standard MFA |
| Additional Strength Required by CA001 | None |
| Individual CA001 Result | Not applied |

### 11.5 Authentication Details Analysis

The Authentication Details section was reviewed to confirm that Jordan Rivera successfully satisfied the applicable standard MFA requirements.


#### Authentication Findings

- The non-targeted identity successfully authenticated.
- Standard MFA satisfied the applicable authentication requirements.
- The custom phishing-resistant authentication requirement did not apply.
- Microsoft's mandatory Azure MFA protections remained applicable.
- The authentication outcome matched the expected behavior.

### 11.6 Conditional Access Policy Analysis

The individual CA001 policy result was reviewed to verify that the custom policy did not apply to Jordan Rivera.

<p align="center">
  <img src="../screenshots/jordan-policy-evaluation.png"
       alt="CA001 Not Applied to Jordan Rivera"
       width="900">
</p>

<p align="center">
  <em>Figure 6: Individual Conditional Access policy result showing Not applied.</em>
</p>

| Policy Evaluation Field | Observed Result |
|---|---|
| Policy Reference | CA001 |
| Policy State | Enabled |
| IT Admins Membership | No |
| Policy Applicability | Not applicable |
| Additional Authentication Strength | None from CA001 |
| Individual Policy Result | Not applied |

### 11.7 Investigation Conclusion

The authentication event confirmed that CA001 correctly remained outside the scope of Jordan Rivera's authentication request.

Jordan successfully authenticated using standard MFA while remaining subject to applicable platform security requirements.

The individual policy evaluation confirmed that the custom phishing-resistant authentication requirement was not applied.

**Investigation Result: PASS**

---

## 12. Investigation 003 — Policy Scope Boundary Validation

### 12.1 Investigation Overview

| Property | Value |
|---|---|
| Investigation Reference | INV-003 |
| Test Identity | Alex Johnson |
| Organizational Role | Standard User |
| Group Membership | Outside both custom groups |
| Investigation Objective | Validate group-based policy scope |
| Investigation Result | PASS |

### 12.2 Expected Behavior

Alex Johnson was not a member of the IT Admins security group.

The custom Conditional Access policy was therefore expected not to apply.

Existing authentication requirements remained applicable independently of CA001.

### 12.3 Observed Results

| Investigation Field | Observed Result |
|---|---|
| IT Admins Membership | No |
| CA001 Applicability | Not applicable |
| Individual CA001 Result | Not applied |
| Custom Authentication Strength Required | No |
| Expected Policy Behavior Confirmed | Yes |

### 12.4 Investigation Conclusion

The policy scope validation confirmed that identities outside the designated IT Admins security group were not subjected to the custom phishing-resistant authentication requirement.

**Investigation Result: PASS**

---

## 13. Comparative Authentication Analysis

The authentication events associated with Sam Lee and Jordan Rivera were compared to determine whether the custom policy successfully differentiated authentication requirements.

| Investigation Metric | Sam Lee | Jordan Rivera |
|---|---|---|
| Organizational Role | IT Admin | Marketing |
| Security Group | IT Admins | Marketing Team |
| Target Resource | Azure management | Azure management |
| Mandatory Azure MFA | Applicable | Applicable |
| CA001 Policy Applicability | Applicable | Not applicable |
| Phishing-Resistant MFA Required by CA001 | Yes | No |
| Authentication Method | FIDO2 passkey | Standard MFA |
| Authentication Outcome | Successful | Successful |
| Individual CA001 Result | Success | Not applied |
| Expected Behavior Confirmed | Yes | Yes |
| Validation Status | PASS | PASS |

### Authentication Flow Comparison

<p align="center">
  <img src="../architecture/authentication-flow.png"
       alt="Comparative Authentication Flow"
       width="1000">
</p>

<p align="center">
  <em>Figure 7: Differentiated authentication requirements based on security group membership.</em>
</p>

### Comparative Findings

The investigation established that:

- Both primary test identities successfully authenticated.
- Both identities remained subject to mandatory Azure MFA protections.
- Sam Lee was required to satisfy phishing-resistant MFA.
- Jordan Rivera was not subject to the custom authentication strength requirement.
- CA001 correctly differentiated authentication requirements.
- Individual policy results matched the intended group-based policy scope.

The primary distinction between the two authentication experiences was authentication strength rather than the presence or absence of MFA.

---

## 14. Conditional Access Result Interpretation

Microsoft Entra ID evaluates applicable Conditional Access policies during authentication.

The overall Conditional Access status and individual policy results provide different types of investigation context.

### 14.1 Individual Policy Results

| Policy Result | Interpretation |
|---|---|
| Success | The applicable policy requirements were satisfied |
| Failure | The applicable policy requirements were not satisfied |
| Not applied | The policy did not apply to the authentication request |
| Report-only: Success | Evaluated requirements were satisfied without enforcement |
| Report-only: Failure | Evaluated requirements were not satisfied |
| Report-only: User action required | Additional user interaction would be required |
| Report-only: Not applied | The report-only policy did not apply |

### 14.2 Observed Policy Results

| Identity | Policy Reference | Individual Result | Interpretation |
|---|---|---|---|
| Sam Lee | CA001 | Success | Targeted policy requirements satisfied |
| Jordan Rivera | CA001 | Not applied | Identity outside custom policy scope |
| Alex Johnson | CA001 | Not applied | Identity outside custom policy scope |

### 14.3 Important Investigation Considerations

A policy result of Not applied does not indicate that an identity authenticated without security controls.

Other Conditional Access policies, Microsoft platform requirements, and authentication protections may remain applicable.

Similarly, an individual policy result of Success does not independently establish that every applicable policy succeeded or that the user possesses authorization to access a requested Azure resource.

---

## 15. Authentication Strength Analysis

The investigation evaluated the distinction between standard MFA and phishing-resistant MFA.

| Authentication Method | MFA | Phishing-Resistant |
|---|---|---|
| Password only | No | No |
| Password + SMS verification | Yes | No |
| Password + Authenticator push | Yes | No |
| Password + Authenticator verification code | Yes | No |
| Microsoft Authenticator phone sign-in | Yes | No |
| FIDO2 passkey | Yes | Yes |
| Windows Hello for Business | Yes | Yes |
| Multifactor certificate-based authentication | Yes | Yes |

FIDO2 passkeys use public-key cryptography and bind authentication to the legitimate relying party.

This provides stronger resistance to credential phishing than conventional password-based MFA methods.

The authentication investigation confirmed that the selected FIDO2 authentication method successfully satisfied the configured phishing-resistant authentication strength.

---

## 16. Authentication Claim and Session Considerations

Authentication requirements may be satisfied through a newly completed authentication step or an existing authentication claim.

Consequently, a user may not always receive a new visible authentication prompt.

Factors influencing the authentication experience include:

- Existing authentication sessions.
- Previously satisfied authentication requirements.
- Authentication claims contained in tokens.
- Registered authentication methods.
- Browser and client behavior.
- Applicable Conditional Access policies.
- Session control configuration.

### Investigation Implication

The absence of a new MFA prompt does not independently establish that MFA was bypassed or that a security policy failed.

Likewise, the presence of an MFA prompt does not independently establish that a particular custom policy caused the requirement.

Authentication details and individual Conditional Access policy results provide stronger validation evidence than visible prompts alone.

---

## 17. Investigation Findings

### Finding FND-001 — Successful Group-Based Policy Targeting

| Property | Value |
|---|---|
| Finding Category | Conditional Access |
| Affected Control | CA001 |
| Observation | Policy applied to the IT Admins test identity |
| Security Impact | Confirms intended policy scope |
| Validation Status | PASS |

The custom policy successfully identified the targeted identity based on security group membership.

### Finding FND-002 — Successful Phishing-Resistant Authentication

| Property | Value |
|---|---|
| Finding Category | Authentication Security |
| Affected Identity | Sam Lee |
| Observation | FIDO2 authentication satisfied the required strength |
| Security Impact | Confirms stronger authentication assurance |
| Validation Status | PASS |

The targeted identity successfully satisfied the configured phishing-resistant authentication requirement.

### Finding FND-003 — Successful Non-Targeted Authentication

| Property | Value |
|---|---|
| Finding Category | Authentication Security |
| Affected Identity | Jordan Rivera |
| Observation | Standard MFA successfully satisfied applicable requirements |
| Security Impact | Confirms differentiated authentication behavior |
| Validation Status | PASS |

The non-targeted identity authenticated successfully without being subjected to the custom authentication strength requirement.

### Finding FND-004 — Correct Policy Scope Boundaries

| Property | Value |
|---|---|
| Finding Category | Policy Assignment |
| Affected Identities | Jordan Rivera and Alex Johnson |
| Observation | CA001 did not apply |
| Security Impact | Confirms accurate group-based policy scope |
| Validation Status | PASS |

Identities outside the IT Admins security group were not subjected to unintended custom policy enforcement.

### Finding FND-005 — Preservation of Mandatory MFA

| Property | Value |
|---|---|
| Finding Category | Platform Authentication Security |
| Observation | Mandatory Azure MFA remained applicable |
| Security Impact | Existing platform security protections preserved |
| Validation Status | PASS |

The revised Conditional Access architecture strengthened authentication requirements without removing existing mandatory MFA protections.

### Finding FND-006 — Successful Telemetry-Based Validation

| Property | Value |
|---|---|
| Finding Category | Security Monitoring |
| Log Source | Microsoft Entra ID Sign-in Logs |
| Observation | Individual policy results matched expected behavior |
| Security Impact | Provides evidence of security control effectiveness |
| Validation Status | PASS |

Authentication telemetry supported verification of the configured identity security controls.

---

## 18. Findings Summary

| Finding ID | Finding | Result |
|---|---|---|
| FND-001 | Group-based policy targeting | PASS |
| FND-002 | Phishing-resistant authentication | PASS |
| FND-003 | Non-targeted authentication | PASS |
| FND-004 | Policy scope boundary validation | PASS |
| FND-005 | Mandatory MFA preservation | PASS |
| FND-006 | Telemetry-based policy validation | PASS |

All documented findings were consistent with the intended Conditional Access architecture.

No outstanding authentication or policy enforcement issues remained following final validation.

---

## 19. Authentication Troubleshooting Analysis

### 19.1 Mandatory Azure MFA

#### Initial Observation

Both targeted and non-targeted identities encountered MFA requirements during the original project implementation.

#### Investigation

Microsoft's mandatory Azure MFA requirements operated independently of the custom Conditional Access policy.

The original policy design could therefore not reliably demonstrate an MFA-versus-no-MFA comparison.

#### Resolution

The policy was redesigned to differentiate authentication strength rather than MFA presence.

#### Final Outcome

Authentication testing and sign-in log analysis confirmed that the revised policy successfully differentiated authentication requirements.

**Status: Resolved**

### 19.2 Passkey Compatibility

#### Initial Observation

A passkey compatibility issue temporarily prevented successful phishing-resistant authentication.

#### Investigation

The issue affected authentication readiness and required resolution before successful live validation.

#### Resolution

The compatibility issue was resolved, allowing successful FIDO2 passkey authentication.

#### Final Outcome

The targeted identity successfully satisfied the phishing-resistant authentication strength, and the individual CA001 policy result confirmed successful enforcement.

**Status: Resolved**

The specific technical cause and remediation steps should be documented separately if retained from the troubleshooting process.

---

## 20. Security Operations Relevance

Microsoft Entra ID sign-in logs are an important source of identity security telemetry for security operations teams.

Although this investigation focused on controlled authentication testing, the same analytical methodology can support legitimate security monitoring and incident investigation activities.

| Security Operations Use Case | Relevant Telemetry |
|---|---|
| Authentication failure investigation | Sign-in status and failure reason |
| Conditional Access troubleshooting | Individual policy results |
| Identity security monitoring | User, resource, and authentication context |
| Authentication method verification | Authentication Details |
| Suspicious sign-in investigation | Network, location, and client information |
| Unauthorized access investigation | Identity and resource context |
| Security control validation | Authentication and policy evaluation results |
| Device-related investigation | Device information |
| Authentication event correlation | Timestamps and correlation identifiers |
| Compliance evidence collection | Authentication and policy outcomes |

### SOC Investigation Workflow

```mermaid
flowchart TD
    A[Identity Security Event]
    A --> B[Identify Relevant Authentication Logs]
    B --> C[Establish Identity Context]
    C --> D[Review Authentication Outcome]
    D --> E[Analyze Authentication Methods]
    E --> F[Review Conditional Access Results]
    F --> G[Correlate Available Context]
    G --> H[Assess Security Significance]
    H --> I[Document Findings]
    I --> J[Escalate or Close as Appropriate]
```

The project demonstrates foundational identity-focused security operations capabilities, including:

- Authentication event investigation.
- Security telemetry interpretation.
- Conditional Access policy analysis.
- Authentication method identification.
- Comparative event analysis.
- Security control validation.
- Technical investigation documentation.

---

## 21. MITRE ATT&CK Security Relevance

The implemented identity security controls are relevant to reducing exposure to several credential-related adversary techniques.

| Technique ID | MITRE ATT&CK Technique | Security Relevance |
|---|---|---|
| T1078 | Valid Accounts | Strong authentication can reduce unauthorized use of compromised credentials |
| T1078.004 | Cloud Accounts | Conditional Access strengthens authentication requirements for cloud identities |
| T1566 | Phishing | Phishing-resistant authentication reduces exposure to credential phishing |
| T1621 | Multi-Factor Authentication Request Generation | Phishing-resistant methods reduce reliance on conventional MFA approval prompts |

This mapping describes the defensive relevance of the implemented controls.

The project did not simulate these adversary techniques or validate dedicated detection rules for them.

---

## 22. Zero Trust Alignment

The authentication investigation demonstrated several identity-focused Zero Trust principles.

### Verify Explicitly

Authentication events were evaluated using identity information, resource context, authentication methods, and applicable security policy requirements.

### Use Least Privilege Access

The custom authentication requirement was restricted to a designated security group and specific Azure management resources.

Authentication requirements remained separate from administrative permissions.

### Assume Breach

Phishing-resistant authentication reduced exposure to credential-based threats.

Authentication monitoring provided visibility into security policy behavior and supported investigation of authentication activity.

### Control Mapping

| Zero Trust Principle | Supporting Evidence |
|---|---|
| Verify Explicitly | Authentication Details and Conditional Access evaluations |
| Use Least Privilege Access | Group-based and resource-specific policy assignments |
| Assume Breach | Phishing-resistant authentication and sign-in telemetry |

---

## 23. Sanitized Sign-in Event Summary

The following table provides a normalized representation of the documented authentication and policy outcomes.

| Event Reference | Identity | Resource | Authentication Method | Authentication Result | CA001 Result |
|---|---|---|---|---|---|
| EVT-001 | Sam Lee | Azure management | FIDO2 passkey | Success | Success |
| EVT-002 | Jordan Rivera | Azure management | Standard MFA | Success | Not applied |
| EVT-003 | Alex Johnson | Azure management | Not documented | Not documented | Not applied |

These event references were created for documentation purposes.

They do not represent original Microsoft Entra request IDs, correlation IDs, or raw exported log records.


## 24. Evidence Inventory

| Evidence ID | Evidence File | Investigation Purpose |
|---|---|---|
| LOG-EV-001 | 19-report-only-results.png | Initial policy applicability validation |
| LOG-EV-002 | 25-sam-sign-in-logs.png | Targeted identity authentication event |
| LOG-EV-003 | 26-sam-authentication-details.png | Phishing-resistant authentication evidence |
| LOG-EV-004 | 27-sam-policy-evaluation.png | Successful CA001 policy evaluation |
| LOG-EV-005 | 28-jordan-sign-in-logs.png | Non-targeted identity authentication event |
| LOG-EV-006 | 29-jordan-authentication-details.png | Standard MFA authentication evidence |
| LOG-EV-007 | 30-jordan-policy-evaluation.png | CA001 non-applicability evidence |

All screenshot evidence is organized within the repository's [screenshots directory](../screenshots/).

Only genuine screenshots captured from the lab environment should be included as implementation evidence.

---

## 25. Log Sanitization and Data Protection

Authentication telemetry may contain sensitive identity, device, network, and organizational information.

Before publishing authentication evidence, environment-specific information should be reviewed and sanitized.

| Data Element | Recommended Treatment |
|---|---|
| Tenant ID | Redact |
| Tenant Domain | Redact or replace |
| User Principal Names | Anonymize where necessary |
| User Object IDs | Redact |
| Security Group Object IDs | Redact |
| Conditional Access Policy Object ID | Redact |
| Subscription IDs | Redact |
| Public IP Addresses | Redact |
| Device IDs | Redact |
| Session Identifiers | Redact |
| Request IDs | Redact where unnecessary |
| Correlation IDs | Redact where unnecessary |
| Precise Location Information | Redact |
| Authentication Tokens | Never publish |
| Passwords | Never publish |
| Passkey Registration QR Codes | Never publish |
| Recovery Information | Never publish |

### Information Retained for Technical Demonstration

- Fictional test identity names.
- Security group names.
- Authentication method categories.
- Authentication outcomes.
- Conditional Access policy name.
- Individual policy evaluation results.
- Authentication strength requirements.
- Public Microsoft-defined resource identifiers.

Sanitization should preserve the technical information necessary to understand the investigation without exposing sensitive environment details.

---

## 26. Investigation Limitations

The investigation was conducted within a controlled identity security lab.

The following limitations apply:

- Authentication activity involved a small number of fictional test identities.
- Authentication events were generated through controlled testing.
- No confirmed malicious authentication incident was investigated.
- No dedicated SIEM platform was integrated.
- No automated identity threat detection rules were implemented.
- Risk-based Conditional Access was not evaluated.
- Device compliance enforcement was not evaluated.
- Enterprise-scale authentication activity was not analyzed.
- Authentication prompt behavior may vary depending on session state.
- Successful authentication does not independently establish resource authorization.
- Normalized event summaries do not replace original authentication log exports.

The investigation demonstrates authentication monitoring and security control validation rather than comprehensive enterprise incident response.

---

## 27. Future Investigation Enhancements

| Enhancement | Technology | Expected Benefit |
|---|---|---|
| Centralized identity monitoring | Microsoft Sentinel | Centralized authentication telemetry |
| Advanced authentication queries | Kusto Query Language | Improved event investigation |
| Identity risk monitoring | Entra ID Protection | Risk-based identity security visibility |
| Authentication dashboards | Azure Monitor Workbooks | Visual authentication monitoring |
| Automated security notifications | Sentinel and Logic Apps | Improved response efficiency |
| Long-term log retention | Log Analytics | Historical authentication analysis |
| Device compliance monitoring | Microsoft Intune | Endpoint security context |
| Privileged access monitoring | Microsoft Entra PIM | Visibility into privileged role activity |
| Authentication trend analysis | Microsoft Sentinel | Identification of authentication patterns |

These enhancements represent potential future project extensions and were not implemented during the current lab.

---

## 28. Lessons Learned

The investigation provided practical experience with:

- Navigating Microsoft Entra ID sign-in logs.
- Identifying relevant authentication events.
- Interpreting authentication telemetry.
- Reviewing authentication methods and outcomes.
- Analyzing individual Conditional Access policy results.
- Distinguishing policy applicability from authentication success.
- Validating phishing-resistant authentication requirements.
- Comparing targeted and non-targeted authentication behavior.
- Understanding mandatory platform authentication requirements.
- Investigating authentication compatibility issues.
- Preserving sensitive information through log sanitization.
- Documenting security investigation findings.
- Applying identity security monitoring techniques.

A key takeaway was that authentication prompts alone are insufficient evidence of successful policy enforcement.

Effective identity security investigations require correlation between authentication details, individual policy results, identity context, and the requested resource.

---

## 29. Final Investigation Summary

| Investigation Metric | Result |
|---|---|
| Documented Investigation Cases | 3 |
| Successful Investigation Cases | 3 |
| Documented Security Findings | 6 |
| Findings Consistent with Expected Behavior | 6 |
| Targeted Authentication | Successful |
| Non-Targeted Authentication | Successful |
| Conditional Access Enforcement | Validated |
| Phishing-Resistant MFA | Validated |
| Policy Scope Boundaries | Validated |
| Authentication Compatibility Issues | Resolved |
| Outstanding Authentication Blockers | None |
| Overall Investigation Result | PASS |

The investigation confirmed that the implemented Conditional Access policy operated as intended.

Sam Lee successfully satisfied the phishing-resistant authentication requirement, while Jordan Rivera successfully authenticated using standard MFA without being subjected to the custom authentication strength requirement.

Individual policy evaluation results confirmed correct group-based targeting.

All documented authentication outcomes and policy evaluations matched expected behavior.

---

## 30. Related Documentation

### Project Documentation

- [Project README](../README.md)
- [Identity Security Architecture](architecture.md)
- [Conditional Access Policy Configuration](conditional-access-policy.json)
- [Authentication Testing Results](testing-results.md)
- [Phishing-Resistant Authentication](phishing-resistant-authentication.md)
- [Passkey Configuration](passkey-configuration.md)
- [Troubleshooting](troubleshooting.md)


## 31. Conclusion

The Microsoft Entra ID sign-in log investigation successfully validated the authentication behavior and Conditional Access policy enforcement associated with the implemented identity security architecture.

Authentication telemetry confirmed that the targeted IT Admins identity satisfied the configured phishing-resistant authentication strength while non-targeted identities remained outside the custom policy scope.

The investigation demonstrated the importance of analyzing authentication details and individual policy evaluation results rather than relying exclusively on visible authentication prompts.

The project provides practical experience in identity security monitoring, authentication event investigation, Conditional Access analysis, security control validation, troubleshooting, and technical investigation documentation.

**Final Investigation Status: Successfully Completed**

**Security Control Validation: PASS**
