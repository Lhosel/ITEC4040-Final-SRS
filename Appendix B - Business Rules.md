---
status: final
accountable: Dean Zhang Mei
---
# Appendix B - Business Rules

| ID | Rule definition | Type of rule | Static or dynamic | Source |
|---|---|---|---|---|
| BR-1 | **Program maximum amounts.** The Faculty of Science runs four internal programs: SNU Minor Research Grants (MRG), Junior SNU Faculty fund (JF), SNU Dean's Fellowship (DF) and Specific Research Grant (SRG). Applicants may request up to **$5,000** under MRG and JF, and up to **$15,000** under DF and SRG. | Constraint | Dynamic | T3 20:31:11; T1 19:50:01 |
| BR-2 | **Adjudication cycles.** MRG and JF are adjudicated in **October**. DF and SRG are adjudicated in **February**, each year. | Fact | Dynamic | T3 20:54:16; T1 19:50:01; T2 21:52:11 |
| BR-3 | **JF eligibility.** The JF program is open only to junior faculty members.  | Constraint | Static | T3 20:31:11; T1 19:50:01 |
| BR-4 | **Department Chair signature.** An application must be signed (approved) by the applicant's Department Chair before the Research Officer processes it. | Constraint | Static | E2, E11; T2 21:37:10 |
| BR-5 | **No repeat award of the same grant.** An applicant who was awarded a grant may not be awarded the same grant again within the past **two years**.  | Constraint | Dynamic | E8 #3 |
| BR-6 | **Required application content.** An application consists of application information: **name, address, rank, home unit** (department or school), and a **short research proposal**; and two attachments: a **budget** for the amount requested, with its **justification** (two-page limit per BR-11); and the applicant's **CV**. | Constraint | Static | E6; E11 |
| BR-7 | **Confidentiality of applications.** Applications and results must remain private to those involved in processing them. Only authorized individuals may access specific information. | Constraint | Static | T3 20:50:37; T2 21:28:59 |
| BR-8 | **Retention limit.** Application records must be purged after **three years at most** (SNU data retention policy). | Constraint | Dynamic | T3 20:49:53; T1 19:39:15 |
| BR-9 | **Eligibility decisions.** The Research Officer checks applications for eligibility, missing parts and errors before they go to the Committee on Research. | Constraint | Static | E6, E8; T3 20:35:33 |
| BR-10 | **Applicant eligibility.** To apply, an applicant must be a faculty member (and must satisfy BR-5). | Constraint | Static | E8 #3 |
| BR-11 | **Length limits.** The research proposal may be at most **750 words**. The budget justification may be at most **2 pages**. The CV may be any length. | Constraint | Dynamic | E6 |
| BR-12 | Eligibility requirements and application deadlines for research grants are communicated through announcements to faculty members. | Constraint | Static | E6 |
| BR-13 | Merit and contribution to student success are each scored from 0 to 10, weighted 70% and 30% respectively. | Computation | Dynamic | E3, E4, E9 |
| BR-14 | The CoR has 11 voting members (nine faculty and two students). | Fact | Dynamic | E4, E9 |
| BR-15 | A CoR member whose own application is discussed must leave the meeting for that discussion. Individual scores are confidential from other members. | Constraint | Static | E9 |
| BR-16 | The CoR determines the number of applications to receive funding and makes funding decisions based on rankings from averaged weighted grades. | Constraint | Static | E3, E4, E9; T4 20:52:21–22 |
| BR-17 | Response letters require the CoR Chair's signature. Additionally, acceptance letters for DF and SRG require the Dean's signature after the CoR Chair's signature. | Constraint | Static | E3; T1 19:45:40–41 |
| BR-18 | The Research Officer informs Accounting of successful applicants and approved amounts. | Constraint | Static | E2, E8 |
| BR-19 | The CoR Chair and Research Officer do not vote. | Constraint | Static | E4, E9 |
| BR-20 | CoR members may revise grades during discussion. | Fact | Static | E4, E9 |

