
# 🧪 Authentication and Conditional Access Testing Results

## 1. Executive Summary

This document presents the authentication testing and security control validation results for the Microsoft Entra ID identity security lab.

Testing was conducted to verify that a group-based Conditional Access policy successfully enforced phishing-resistant multifactor authentication (MFA) for designated IT personnel accessing Azure management resources.

The implementation was validated through comparative authentication testing, report-only policy evaluation, live policy enforcement, and Microsoft Entra ID sign-in log analysis.

All documented authentication outcomes and policy evaluations matched expected behavior.

**Overall Validation Status: PASS**

---

## 2. Testing Objectives

The primary objectives of testing were to:

- Verify security group membership and policy targeting.
- Validate FIDO2 passkey registration and authentication.
- Confirm phishing-resistant authentication strength enforcement.
- Evaluate Conditional Access behavior in report-only mode.
- Verify successful live policy enforcement.
- Confirm that conventional MFA alone could not satisfy the custom policy.
- Validate authentication behavior for non-targeted users.
- Confirm that Microsoft's mandatory Azure MFA protections remained applicable.
- Analyze individual Conditional Access policy results.
- Verify authentication outcomes using sign-in telemetry.

---

## 3. Testing Environment

| Component | Configuration |
|---|---|
| Identity Provider | Microsoft Entra ID |
| Cloud Platform | Microsoft Azure |
| Authentication Platform | Microsoft Entra Authentication Methods |
| Policy Engine | Conditional Access |
| Strong Authentication Method | FIDO2 passkey |
| Standard Authentication Method | Standard MFA |
| Protected Resource | Windows Azure Service Management API |
| Monitoring Platform | Microsoft Entra ID Sign-in Logs |
| Environment Type | Controlled identity security lab |
| Policy Deployment State | Enabled |
| Testing Status | Completed |

---

## 4. Test Identities

Three fictional cloud-based identities were used to represent different organizational responsibilities and authentication requirements.

| Test Identity | Organizational Role | Security Group | Expected Authentication Requirement |
|---|---|---|---|
| Sam Lee | IT Admin | IT Admins | Phishing-resistant MFA |
| Jordan Rivera | Marketing | Marketing Team | Standard MFA permitted |
| Alex Johnson | Standard User | Outside both custom groups | Standard MFA permitted |

Sam Lee served as the targeted test identity.

Jordan Rivera and Alex Johnson served as comparison identities outside the scope of the custom Conditional Access policy.

All identities remained subject to applicable Microsoft platform authentication requirements.

---

## 5. Security Control Under Test

| Configuration | Value |
|---|---|
| Policy Reference | CA001 |
| Policy Name | CA001 - Require Phishing-Resistant MFA for IT Admins |
| Included Group | IT Admins |
| Target Resource | Windows Azure Service Management API |
| Grant Control | Require authentication strength |
| Authentication Strength | Phishing-resistant MFA |
| Initial State | Report-only |
| Final State | Enabled |
| Additional Conditions | None |
| Session Controls | None |

### Related Configuration

- [Conditional Access Policy JSON](../configuration/conditional-access-policy.json)
- [Conditional Access Policy Documentation](conditional-access-policy.md)
- [Identity Security Architecture](architecture.md)

---

## 6. Testing Methodology

Testing was organized into five phases.

| Phase | Testing Activity | Purpose |
|---|---|---|
| Phase 1 | Configuration validation | Verify identities, groups, and policy assignments |
| Phase 2 | Authentication readiness | Verify passkey registration and compatibility |
| Phase 3 | Report-only evaluation | Confirm policy targeting before enforcement |
| Phase 4 | Live authentication testing | Validate differentiated authentication requirements |
| Phase 5 | Sign-in log analysis | Confirm authentication outcomes and policy evaluations |

### Testing Workflow

```mermaid
flowchart TD
    A[Validate Identity Configuration]
    A --> B[Verify Security Group Membership]
    B --> C[Validate Authentication Readiness]
    C --> D[Evaluate Report-Only Policy]
    D --> E[Enable Conditional Access Policy]
    E --> F[Perform Comparative Authentication Tests]
    F --> G[Review Authentication Details]
    G --> H[Review Individual Policy Results]
    H --> I[Compare Expected and Observed Results]
    I --> J{Results Match Expectations?}
    J -->|Yes| K[Validation Passed]
    J -->|No| L[Investigate and Retest]
    L --> F
```

Authentication prompts were evaluated alongside sign-in telemetry rather than being treated as the sole evidence of successful policy enforcement.

---

## 7. Configuration Validation

Configuration validation established that the required identity and authentication components were available before live policy enforcement.

| Validation ID | Component | Expected Configuration | Observed Configuration | Result |
|---|---|---|---|---|
| CV-001 | User Directory | Three cloud-based test identities | Configured as expected | PASS |
| CV-002 | IT Admins Group | Sam Lee assigned | Assigned as expected | PASS |
| CV-003 | Marketing Team Group | Jordan Rivera assigned | Assigned as expected | PASS |
| CV-004 | FIDO2 Authentication Method | Enabled for IT Admins | Configured as expected | PASS |
| CV-005 | Passkey Registration | Compatible passkey registered | Registration successful | PASS |
| CV-006 | Conditional Access Assignment | IT Admins targeted | Configured as expected | PASS |
| CV-007 | Target Resource | Azure management resources | Configured as expected | PASS |
| CV-008 | Authentication Strength | Phishing-resistant MFA | Configured as expected | PASS |
| CV-009 | Policy State | Enabled following validation | Enabled | PASS |

### Configuration Evidence

<p align="center">
  <img src="../screenshots/it-admins-members.png"
       alt="IT Admins Security Group Membership"
       width="850">
</p>

<p align="center">
  <em>Figure 1: IT Admins security group membership.</em>
</p>

<p align="center">
  <img src="../screenshotsauthentication-strengths.png"
       alt="Phishing-Resistant MFA Grant Control"
       width="850">
</p>

<p align="center">
  <em>Figure 2: Configured phishing-resistant authentication strength.</em>
</p>

---

## 8. Authentication Readiness Validation

Before live enforcement, authentication readiness was evaluated to ensure the targeted identity could satisfy the configured authentication strength.

| Validation Field | Observed Result |
|---|---|
| Authentication Method | FIDO2 passkey |
| Target Identity | Sam Lee |
| Authentication Method Eligibility | Confirmed |
| Passkey Registration | Successful |
| Initial Compatibility Issue | Encountered |
| Compatibility Issue Status | Resolved |
| Authentication Readiness | Confirmed |
| Final Validation Result | PASS |

<p align="center">
  <img src="../screenshots/passkey-registration.png"
       alt="Registered FIDO2 Passkey"
       width="850">
</p>

<p align="center">
  <em>Figure 3: Successful passkey registration for the targeted identity.</em>
</p>

---

## 9. Authentication Test Case Summary

Eight validation scenarios were organized to assess authentication behavior and Conditional Access policy evaluation.

| Test ID | Test Scenario | Expected Result | Observed Result | Status |
|---|---|---|---|---|
| CA-TC-001 | Sam evaluated in report-only mode | CA001 applicable | CA001 applicable | PASS |
| CA-TC-002 | Jordan evaluated in report-only mode | CA001 not applied | CA001 not applied | PASS |
| CA-TC-003 | Sam attempts standard MFA | Stronger authentication required | Stronger authentication required | PASS |
| CA-TC-004 | Sam authenticates using FIDO2 | Required authentication strength satisfied | Required authentication strength satisfied | PASS |
| CA-TC-005 | Jordan authenticates using standard MFA | Authentication successful | Authentication successful | PASS |
| CA-TC-006 | Alex evaluated outside the targeted group | CA001 not applied | CA001 not applied | PASS |
| CA-TC-007 | Review Sam's individual policy result | Success | Success | PASS |
| CA-TC-008 | Review Jordan's individual policy result | Not applied | Not applied | PASS |

---

## 10. Detailed Test Cases


### Test Case CA-TC-001 — Successful Phishing-Resistant Authentication

#### Objective

Verify that Sam Lee could successfully satisfy the enforced authentication strength using a registered FIDO2 passkey.

#### Test Configuration

| Parameter | Value |
|---|---|
| Test Identity | Sam Lee |
| Security Group | IT Admins |
| Target Resource | Azure management |
| Authentication Method | FIDO2 passkey |
| Required Authentication Strength | Phishing-resistant MFA |
| Policy State | Enabled |

#### Test Procedure

1. Initiate an Azure management sign-in using Sam Lee.
2. Authenticate using the registered FIDO2 passkey.
3. Complete the applicable authentication requirements.
4. Verify successful authentication.
5. Review the corresponding authentication details and Conditional Access results.

#### Expected Result

The registered FIDO2 passkey should satisfy the phishing-resistant MFA authentication strength.

Authentication should complete successfully when all applicable requirements are satisfied.

#### Observed Result

| Validation Field | Result |
|---|---|
| FIDO2 Authentication | Successful |
| Required Authentication Strength | Phishing-resistant MFA |
| Authentication Strength Satisfied | Yes |
| Authentication Outcome | Successful |
| Individual CA001 Result | Success |
| Expected Behavior Confirmed | Yes |

**Test Result: PASS**

#### Evidence

<p align="center">
  <img src="../screenshots/sam-passkey-authentication.png"
       alt="Successful FIDO2 Passkey Authentication"
       width="850">
</p>

<p align="center">
  <em>Figure 6: FIDO2 passkey authentication for Sam Lee.</em>
</p>

---

### Test Case CA-TC-005 — Successful Standard MFA Authentication

#### Objective

Verify that a non-targeted identity could authenticate using standard MFA without being subjected to the custom phishing-resistant authentication requirement.

#### Test Configuration

| Parameter | Value |
|---|---|
| Test Identity | Jordan Rivera |
| Security Group | Marketing Team |
| Target Resource | Azure management |
| Authentication Method | Standard MFA |
| Policy State | Enabled |

#### Test Procedure

1. Initiate an Azure management sign-in using Jordan Rivera.
2. Complete the applicable standard MFA requirements.
3. Verify successful authentication.
4. Review the corresponding sign-in event.
5. Confirm that CA001 did not apply.

#### Expected Result

Jordan Rivera should successfully authenticate using standard MFA, provided all applicable authentication requirements are satisfied.

CA001 should not impose the additional phishing-resistant authentication requirement.

#### Observed Result

| Validation Field | Result |
|---|---|
| Standard MFA | Successful |
| CA001 Applicable | No |
| Additional Authentication Strength Required by CA001 | None |
| Authentication Outcome | Successful |
| Individual CA001 Result | Not applied |
| Expected Behavior Confirmed | Yes |

**Test Result: PASS**

#### Evidence

<p align="center">
  <img src="../screenshots/jordan-standard-mfa.png"
       alt="Jordan Rivera Standard MFA Authentication"
       width="850">
</p>

<p align="center">
  <em>Figure 8: Successful standard MFA authentication for a non-targeted identity.</em>
</p>

---

### Test Case CA-TC-006 — Identity Outside Custom Security Groups

#### Objective

Verify that an identity outside both custom security groups was not subjected to the CA001 authentication strength requirement.

#### Test Configuration

| Parameter | Value |
|---|---|
| Test Identity | Alex Johnson |
| Group Membership | Outside both custom groups |
| Target Resource | Azure management |
| Policy State | Enabled |

#### Expected Result

CA001 should not apply because Alex Johnson is not a member of the IT Admins security group.

Existing Microsoft authentication requirements and other applicable security policies should remain in effect.

#### Observed Result

| Validation Field | Result |
|---|---|
| IT Admins Membership | No |
| CA001 Applicability | Not applied |
| Additional Authentication Strength Requirement | None from CA001 |
| Existing Authentication Requirements | Unchanged |
| Expected Behavior Confirmed | Yes |

**Test Result: PASS**

---

### Test Case CA-TC-007 — Targeted User Sign-in Log Validation

#### Objective

Verify that Microsoft Entra ID sign-in telemetry confirmed successful enforcement of CA001 for Sam Lee.

#### Test Procedure

1. Navigate to Microsoft Entra ID sign-in logs.
2. Locate the relevant successful authentication event for Sam Lee.
3. Review the Authentication Details section.
4. Review the Conditional Access section.
5. Locate the individual CA001 policy result.
6. Compare the recorded authentication behavior against the expected policy requirement.

#### Expected Result

The sign-in event should confirm successful authentication and satisfaction of the phishing-resistant authentication requirement.

The individual CA001 policy result should indicate Success.

#### Observed Result

| Telemetry Field | Observed Result |
|---|---|
| User | Sam Lee |
| Target Resource | Azure management |
| Authentication Method | FIDO2 passkey |
| Authentication Outcome | Successful |
| CA001 Applicable | Yes |
| Individual CA001 Result | Success |
| Authentication Strength Satisfied | Yes |
| Expected Behavior Confirmed | Yes |

**Test Result: PASS**

#### Evidence

<p align="center">
  <img src="../screenshots/sign-in-logs.png"
       alt="Sam Lee Sign-in Logs"
       width="850">
</p>

<p align="center">
  <em>Figure 9: Authentication event for the targeted identity.</em>
</p>




---

### Test Case CA-TC-008 — Non-Targeted User Sign-in Log Validation

#### Objective

Verify that Microsoft Entra ID sign-in telemetry confirmed CA001 did not apply to Jordan Rivera.

#### Test Procedure

1. Locate the relevant successful authentication event for Jordan Rivera.
2. Review the Authentication Details section.
3. Review the Conditional Access section.
4. Locate the individual CA001 policy result.
5. Compare the recorded authentication behavior against the expected policy scope.

#### Expected Result

Jordan Rivera should successfully satisfy applicable standard MFA requirements.

The individual CA001 policy result should indicate Not applied.

#### Observed Result

| Telemetry Field | Observed Result |
|---|---|
| User | Jordan Rivera |
| Target Resource | Azure management |
| Authentication Method | Standard MFA |
| Authentication Outcome | Successful |
| CA001 Applicable | No |
| Individual CA001 Result | Not applied |
| Additional Strength Required by CA001 | None |
| Expected Behavior Confirmed | Yes |

**Test Result: PASS**

#### Evidence

<p align="center">
  <img src="../screenshots/sign-in-logs.png"
       alt="Jordan Rivera Sign-in Logs"
       width="850">
</p>

<p align="center">
  <em>Figure 12: Authentication event for the non-targeted identity.</em>
</p>


<p align="center">
  <img src="../screenshots/jordan-policy-evaluation.png"
       alt="Conditional Access Policy Not Applied"
       width="850">
</p>

<p align="center">
  <em>Figure 14: CA001 correctly identified as not applied.</em>
</p>

---

## 11. Comparative Authentication Analysis

The authentication results demonstrated that the custom Conditional Access policy successfully differentiated authentication requirements based on security group membership.

| Validation Metric | Sam Lee | Jordan Rivera |
|---|---|---|
| Security Group | IT Admins | Marketing Team |
| Mandatory Azure MFA | Required | Required |
| CA001 Applicable | Yes | No |
| Phishing-Resistant MFA Required by CA001 | Yes | No |
| Standard MFA Alone Sufficient | No | Yes, for tested requirements |
| Authentication Method Tested | FIDO2 passkey | Standard MFA |
| Authentication Outcome | Successful | Successful |
| Individual CA001 Result | Success | Not applied |
| Expected Behavior Confirmed | Yes | Yes |
| Validation Status | PASS | PASS |

### Authentication Flow Comparison

```mermaid
flowchart TD
    A[Azure Management Sign-in]
    A --> B[Microsoft Entra ID]
    B --> C[Conditional Access Evaluation]

    C --> D[Sam Lee - IT Admins]
    C --> E[Jordan Rivera - Marketing]

    D --> F[CA001 Applied]
    E --> G[CA001 Not Applied]

    F --> H[Phishing-Resistant MFA Required]
    G --> I[Existing MFA Requirements]

    H --> J[FIDO2 Passkey]
    I --> K[Standard MFA]

    J --> L[Authentication Successful]
    K --> M[Authentication Successful]

    L --> N[CA001 Result: Success]
    M --> O[CA001 Result: Not Applied]

    N --> P[Sign-in Log Validation]
    O --> P

    P --> Q[Expected Behavior Confirmed]
```

Both identities authenticated successfully, but the authentication assurance requirements differed according to the configured policy scope.

Successful authentication remained separate from authorization to individual Azure resources.

---

## 12. Conditional Access Evaluation Results

### Individual Policy Results

| Identity | Policy Reference | Policy State | Policy Applicability | Individual Policy Result |
|---|---|---|---|---|
| Sam Lee | CA001 | Enabled | Applicable | Success |
| Jordan Rivera | CA001 | Enabled | Not applicable | Not applied |
| Alex Johnson | CA001 | Enabled | Not applicable | Not applied |

### Policy Result Interpretation

| Result | Interpretation |
|---|---|
| Success | The applicable policy requirements were satisfied |
| Failure | The applicable policy requirements were not satisfied |
| Not applied | The policy did not apply to the sign-in |
| Report-only: Success | The evaluated report-only requirements were satisfied |
| Report-only: Failure | The evaluated report-only requirements were not satisfied |
| Report-only: User action required | Additional user interaction would be required |
| Report-only: Not applied | The report-only policy did not apply |

Individual policy results were used to distinguish CA001 behavior from the overall Conditional Access status.

A non-targeted identity may still encounter MFA requirements imposed by Microsoft or other applicable policies.

---

## 13. Issues Encountered During Testing

### Issue ISS-001 — Mandatory Azure MFA

| Property | Description |
|---|---|
| Issue Reference | ISS-001 |
| Affected Component | Original Conditional Access design |
| Issue Type | Platform authentication requirement |
| Impact | Prevented a reliable MFA-versus-no-MFA comparison |
| Status | Resolved |

#### Description

The original implementation attempted to demonstrate selective MFA enforcement by targeting only members of the IT Admins security group.

However, Microsoft's mandatory MFA requirements for Azure management resources resulted in both targeted and non-targeted identities encountering MFA requirements.

#### Resolution

The Conditional Access policy was redesigned to enforce phishing-resistant MFA rather than conventional MFA.

The revised architecture differentiated authentication strength instead of the presence or absence of MFA.

#### Retest Outcome

Comparative authentication testing confirmed that the targeted identity was required to satisfy the phishing-resistant authentication strength while the non-targeted identity successfully authenticated using standard MFA.

**Retest Result: PASS**

---

### Issue ISS-002 — Passkey Compatibility

| Property | Description |
|---|---|
| Issue Reference | ISS-002 |
| Affected Component | FIDO2 authentication |
| Issue Type | Authentication compatibility |
| Impact | Initially prevented successful phishing-resistant authentication |
| Status | Resolved |

#### Description

A passkey compatibility issue was encountered during implementation, temporarily preventing successful FIDO2 authentication.

#### Resolution

The compatibility issue was investigated and resolved, allowing the registered passkey to be used successfully during authentication testing.

#### Retest Outcome

Sam Lee successfully authenticated using the FIDO2 passkey and satisfied the configured phishing-resistant authentication strength.

The individual Conditional Access policy result confirmed successful enforcement.

**Retest Result: PASS**

---

## 14. Issue Resolution Summary

| Issue ID | Issue | Resolution | Retest Result | Final Status |
|---|---|---|---|---|
| ISS-001 | Mandatory Azure MFA affected original design | Redesigned policy using authentication strengths | PASS | Resolved |
| ISS-002 | Passkey compatibility issue | Compatibility issue resolved | PASS | Resolved |

No outstanding authentication blockers remained following successful validation.

---

## 15. Security Control Validation Matrix

| Control ID | Security Control | Validation Method | Result |
|---|---|---|---|
| SC-001 | Centralized identity management | User directory review | PASS |
| SC-002 | Group-based policy assignment | Security group and policy review | PASS |
| SC-003 | Resource-specific policy targeting | Conditional Access configuration review | PASS |
| SC-004 | Authentication method eligibility | FIDO2 policy review | PASS |
| SC-005 | Passkey registration | Authentication method validation | PASS |
| SC-006 | Controlled policy deployment | Report-only evaluation | PASS |
| SC-007 | Phishing-resistant MFA enforcement | Live authentication testing | PASS |
| SC-008 | Non-targeted authentication | Comparative authentication testing | PASS |
| SC-009 | Mandatory MFA preservation | Authentication behavior comparison | PASS |
| SC-010 | Authentication monitoring | Sign-in log analysis | PASS |
| SC-011 | Individual policy evaluation | Conditional Access telemetry review | PASS |

The validation matrix maps the documented test outcomes to the security controls implemented within the lab.

---

## 16. Testing Metrics

### Authentication Test Summary

| Metric | Result |
|---|---|
| Documented Authentication and Policy Test Scenarios | 8 |
| Passed | 8 |
| Failed at Final Validation | 0 |
| Pending | 0 |
| Blocked at Final Validation | 0 |
| Final Pass Rate | 100% |
| Implementation Issues Documented | 2 |
| Issues Resolved | 2 |
| Outstanding Authentication Issues | 0 |
| Overall Result | PASS |

The pass rate represents the final outcomes of the eight documented validation scenarios following troubleshooting and retesting.

It does not imply that no issues occurred during implementation.


## 27. Conclusion

The authentication testing and security control validation process confirmed the successful implementation of a group-based identity security architecture using Microsoft Entra ID.

The custom Conditional Access policy successfully enforced phishing-resistant authentication for designated IT personnel while allowing non-targeted identities to satisfy existing authentication requirements using standard MFA.

The project demonstrates practical experience in identity and access management, authentication security, Conditional Access administration, controlled policy deployment, troubleshooting, authentication telemetry analysis, and security control validation.

**Final Project Validation: PASS**
