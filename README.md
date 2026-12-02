---
status: final
---

# SNU Research Grant Management System

## Software Requirements Specification


## 1. Introduction
- [1.1 Purpose](introduction/1.1-purpose.md)
- [1.2 Document Conventions](introduction/1.2-document-conventions.md)
- [1.3 Project Scope](introduction/1.3-project-scope.md)

## 2. Overall Description
- [2.1 Product Perspective](overall-description/2.1-product-perspective.md)
- [2.2 User Classes and Characteristics](overall-description/2.2-user-classes.md)
- [2.3 Operating Environment](overall-description/2.3-operating-environment.md)
- [2.4 Design and Implementation Constraints](overall-description/2.4-design-constraints.md)
- [2.5 Assumptions and Dependencies](overall-description/2.5-assumptions-dependencies.md)


## 3. System Features

### 3.0 Overview
SNU Research Grant Management System supports four areas: grant calls and applications, approval and screening, committee review, decisions and follow-up. The diagram groups the use cases by the areas. Each line connects an actor to the use case they participate in.

```mermaid
flowchart LR
    FA["Faculty Applicant"];
    RO["Research Officer"];
    DC["Department Chair"];
    CORM["Committee on Research Member"];
    VM["Voting Committee on Research Member"];
    COR["Committee on Research"];
    CORC["Committee on Research Chair"];
    DEAN["Dean"];
    ACC["Accounting"];

    subgraph SNU["SNU Research Grant Management System"]
        subgraph S31["3.1 Grant Call and Applications"]
            U311(["3.1.1 Open Grant Call"]);
            U312(["3.1.2 Submit Grant Application"]);
            U313(["3.1.3 View Grant Application and Status"]);
            U314(["3.1.4 Edit Grant Application"]);
            U315(["3.1.5 Withdraw Grant Application"]);
        end

        subgraph S32["3.2 Approval and Screening"]
            U321(["3.2.1 Endorse Grant Application"]);
            U322(["3.2.2 Verify Eligibility and Completeness"]);
            U323(["3.2.3 Request Application Corrections"]);
        end

        subgraph S33["3.3 Committee Review"]
            U331(["3.3.1 Distribute Eligible Applications for Secure Review"]);
            U332(["3.3.2 Review Assigned Application"]);
            U333(["3.3.3 Record Scores and Comments"]);
        end

        subgraph S34["3.4 Decisions and Follow-up"]
            U341(["3.4.1 Record Funding Decisions"]);
            U342(["3.4.2 Prepare, Sign and Send Decision Letters"]);
            U343(["3.4.3 Send Approved Award Details to Accounting"]);
            U344(["3.4.4 Generate Grant Reports"]);
        end
    end

    RO --- U311;
    FA --- U312;
    RO --- U312;
    FA --- U313;
    FA --- U314;
    RO --- U314;
    FA --- U315;

    DC --- U321;
    RO --- U322;
    RO --- U323;
    FA --- U323;

    RO --- U331;
    CORM --- U331;
    CORM --- U332;
    VM --- U333;

    RO --- U341;
    COR --- U341;
    RO --- U342;
    CORC --- U342;
    DEAN --- U342;
    FA --- U342;
    RO --- U343;
    ACC --- U343;
    RO --- U344;
```

### 3.1 Grant Call and Applications
Research Officer opens grant calls, and faculty applicants can submit, view, correct or withdraw applications.
- [3.1.1 Open Grant Call](use-cases/3.1.1-open-grant-call.md)
- [3.1.2 Submit Grant Application](use-cases/3.1.2-submit-grant-application.md)
- [3.1.3 View Grant Application and Status](use-cases/3.1.3-view-grant-application-and-status.md)
- [3.1.4 Edit Grant Application](use-cases/3.1.4-edit-grant-application.md)
- [3.1.5 Withdraw Grant Application](use-cases/3.1.5-withdraw-grant-application.md)

### 3.2 Approval and Screening
Department Chair endorses applications, and Research officer checks eligibility and completeness and requests corrections when needed.
- [3.2.1 Endorse Grant Application](use-cases/3.2.1-endorse-grant-application.md)
- [3.2.2 Verify Eligibility and Completeness](use-cases/3.2.2-verify-eligibility-and-completeness.md)
- [3.2.3 Request Application Corrections](use-cases/3.2.3-request-application-corrections.md)

### 3.3 Committee Review
Research Officer releases eligible applications to committee, whose voting members review them and record scores and comments.
- [3.3.1 Distribute Eligible Applications for Secure Review](use-cases/3.3.1-distribute-eligible-applications-for-secure-review.md)
- [3.3.2 Review Assigned Application](use-cases/3.3.2-review-assigned-application.md)
- [3.3.3 Record Scores and Comments](use-cases/3.3.3-record-scores-and-comments.md)

### 3.4 Decisions and Follow-up
Research Officer records the committee's funding decisions, coordinates signed decision letters, sends approved award details to Accounting, and generates grant reports.
- [3.4.1 Record Funding Decisions](use-cases/3.4.1-record-funding-decisions.md)
- [3.4.2 Prepare, Sign and Send Decision Letters](use-cases/3.4.2-prepare-sign-and-send-decision-letters.md)
- [3.4.3 Send Approved Award Details to Accounting](use-cases/3.4.3-send-approved-award-details-to-accounting.md)
- [3.4.4 Generate Grant Reports](use-cases/3.4.4-generate-grant-reports.md)

## 4. Data Requirements
- [4.1 Entity Relationship Diagram](data-requirements/4.1-er-diagram.md)
- [4.2 Data Dictionary](data-requirements/4.2-data-dictionary.md)
- [4.3 Data Acquisition, Integrity, Retention and Disposal](data-requirements/4.3-acquisition-integrity-retention-disposal.md)

## 5. External Interface Requirements
### 5.1 User Interfaces
- [5.1 User Interfaces](external-interfaces/5.1-user-interfaces.md)

### 5.2 Software Interfaces
- [5.2 Software Interfaces](external-interfaces/5.2-software-interfaces.md): Keycloak, HR, SIS and the Accounting award notice

### 5.3 Hardware Interfaces
N/A. RGMS runs in a standard web browser and uses no specialized hardware.

### 5.4 Communication Interfaces
- [5.4 Communication Interfaces](external-interfaces/5.4-communication-interfaces.md): HTTPS, email notifications and time synchronization

## 6. Quality Attributes
Quality requirements are tied to specific features and use cases, and each has a measurable fit criterion. Figures marked *proposed target* are still to be validated with SNU IT.

### 6.1 Usability
- [6.1 Usability](quality-attributes/6.1-usability.md)

### 6.2 Performance
- [6.2 Performance](quality-attributes/6.2-performance.md)

### 6.3 Security
- [6.3 Security](quality-attributes/6.3-security.md): includes the role-based CRUD matrix

### 6.4 Safety
N/A. RGMS controls no physical device, and its failure cannot cause physical harm.

### 6.5 Availability
- [6.5 Availability](quality-attributes/6.5-availability.md)

### 6.6 Integrity
- [6.6 Integrity](quality-attributes/6.6-integrity.md)

### 6.7 Robustness
- [6.7 Robustness](quality-attributes/6.7-robustness.md)

### 6.8 Reliability
- [6.8 Reliability](quality-attributes/6.8-reliability.md)

Interoperability is covered in 5.2 Software Interfaces and is not repeated here.

## Appendices
- [Glossary](appendices/glossary.md)
- [Business Rules](appendices/business-rules.md)
- [Domain Evidence](appendices/domain-evidence.md)
- [Data Dictionary](appendices/data-dictionary.md)

## Changes Since Inspected Draft
Issue numbers refer to inspection feedback group received. Section numbers refer to the final SRS of our group.
- **Issue 1 - Project Scope:** Section 1.3 now includes link to our Vision and Scope presentation video.
- **Issues 5, 6, and 9 - Corrections and application status:** Overview diagram in Section 3.0 includes **Request Application Corrections**. Sections 3.2.3 and 3.1.4 explains how an application moves from **Corrections Requested** back to **Submitted** after successful resubmission. If resubmission fails, previous submission and status are kept.
- **Issue 17 - End of the Grant Cycle:** Section 4.3 now states the proposed event that starts the three-year retention period: final decisions have been communicated to applicants and Accounting has been notified of approved awards. We labelled it under assumption since stakeholder evidence establishes the retention period but leaves the start date open.
- **Issue 18 - Interface Outages:** Section 5.2 now describes what happens when university services are unavailable. For example if SIS does not respond, system denies student committee access for that sign-in and notifies Research Officer.
- **Issue 23 - Repeat Awards:** Section 4.3 records our interpretation of BR-5: "same grant" refers to the same grant program, and the two-year interval is measured between award dates. Both details are marked as assumptions.

For the complete final SRS, we added data model in Section 4.1 and data dictionary in Appendix. We also expanded Section 3.3 and 3.4 to cover committee review, scoring, funding decisions, decision letters, the Accounting hand-off, and reporting. Evidence references in each use case explain why it was included.