---
status: final
---

# Appendix C: Data Dictionary

T = Transcript from the Scope & Vision Annex.  
E = Email evidence from the Scope & Vision Annex.  
BR = Business rule from Appendix B.

|Data element|Description|Composition or data type|Length|Values|
|-|-|-|-|-|
|AccountingNotification|Successful applicants and approved amounts to Accounting (E8).|notificationStatus|-|-|
|address|Applicant address (E6).|Text|TBD|-|
|AdjudicationMeeting|Committee meeting to rate applications (T4, E8).|meetingDate + numberOfAwards|-|-|
|adjudicationMonth|Annual adjudication month (BR-2).|Month|-|February or October, according to program|
|applicantName|Name given on application (E6).|Text|TBD|-|
|applicationStatus|Current application state.|Enumerated text|TBD|Final vocabulary TBD|
|ApplicationVersion|Application information kept for each submitted version (E6).|applicantName + address + rank + homeUnit + (submittedAt) + (Proposal) + (Budget) + (CV)|-|-|
|approvalStatus|Department Chair application status.|Enumerated text|TBD|Final vocabulary TBD|
|auditAction|Activity recorded.|Enumerated text|TBD|View, change, status transition|
|AuditEvent|Record of activity in application.|auditAction + auditTimestamp|-|-|
|auditTimestamp|Time of recorded activity.|Date and time|-|-|
|averageWeightedGrade|Average of committee members’ weighted grades (BR-16).|Number (calculated)|-|0–10; absent before grading|
|awardedAmount|Approved funding (E8).|Decimal number|-|Within program maximum; absent if rejected|
|Budget|Requested funding and reasoning (E6).|requestedAmount + budgetJustification|-|-|
|budgetJustification|reasoning behind requested funding (E6, BR-11).|Document|2 pages maximum|Scope of page limit to confirm|
|callTitle|Title of the grant announcement.|Text|TBD|-|
|CV|Applicant resume(E6).|cvDocument|-|-|
|cvDocument|Applicant CV (E6).|Document|Any length|-|
|deadline|Application submission deadline (E6).|Date or date and time|-|Exact time convention TBD|
|Decision|Funding outcome (E8).|decisionOutcome + (awardedAmount)|-|-|
|DecisionLetter|Letter that gives outcome (E3).|letterContent|-|-|
|decisionOutcome|Committee funding decision (E8).|Enumerated text|-|Accepted or rejected|
|eligibilityRules|Eligibility requirements communicated to the faculty (E6).|Text|TBD|-|
|Endorsement|Department Chair approval (E2, E11).|approvalStatus|-|-|
|EvaluationScore|Individual committee evaluation (E3, E4, E9).|meritScore + studentSuccessScore + weightedGrade|-|-|
|GrantAnnouncement|Announcement of application requirements (E6).|callTitle + deadline + eligibilityRules + requiredMaterials|-|-|
|GrantApplication|Application for research funding.|applicationStatus + (averageWeightedGrade) + 1:n{ApplicationVersion}|-|-|
|GrantProgram|Internal research grant program (T1).|programName + maxFunding + adjudicationMonth|-|-|
|homeUnit|Applicant department or school (E6).|Text|TBD|-|
|LetterApproval|Required letter signature (T1).|signature|-|-|
|letterContent|Content of response letter (E3).|Document|TBD|-|
|maxFunding|Program funding limit (BR-1).|Decimal number|-|$5,000 MRG/JF; $15,000 DF/SRG|
|meetingDate|Date of adjudication meeting.|Date|-|-|
|meritScore|Proposal merit rating (BR-13).|Number|-|0–10|
|name|Participant name|Text|TBD|-|
|notificationStatus|Whether accounting communication has occurred.|Enumerated text|TBD|Final vocabulary TBD|
|numberOfAwards|Number of applications selected for funding (BR-16).|Nonnegative integer|-|-|
|Participant|Person involved in grant processing (T4, E9).|userId + name + 1:n{role}|-|-|
|programName|Name of internal grant program (BR-1).|Text|TBD|MRG, JF, DF, SRG program names as defined in BR-1|
|Proposal|Research proposal (E6).|proposalContent|-|-|
|proposalContent|Research proposal (BR-11).|Text|750 words maximum|-|
|rank|Applicant academic rank (E6).|Text|TBD|-|
|requestedAmount|Funding requested (BR-1, E6).|Decimal number|-|Up to program maximum|
|requiredMaterials|Materials required for an application (E6, BR-6).|Text|TBD|-|
|role|Participant responsibility|Enumerated text|TBD|Faculty applicant, Department Chair, CoR member, CoR Chair, Research Officer, Dean|
|signature|Required approval signature (BR-17).|Signature|TBD|Technology not prescribed|
|studentSuccessScore|Contribution to student success (BR-13).|Number|-|0–10|
|submittedAt|Timestamp of submitted version.|Date and time|-|-|
|userId|Participant identifier obtained from Keycloak (E10).|Identifier|TBD|-|
|weightedGrade|Calculated individual grade (BR-13).|Number (calculated)|-|0.7 × meritScore + 0.3 × studentSuccessScore; 0–10|
