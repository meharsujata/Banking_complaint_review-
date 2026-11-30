# Functional Requirements Document

**Project** — Banking Fees and Interest Complaints Analysis  
**Status** — Draft

## Complaint Analysis Report

| ID | BRD reference | Functional requirement | How to verify |
| --- | --- | --- | --- |
| FR-01 | BR-01 | Use the CFPB `Date received` to select complaints from April 1 through June 30, 2026. Count each `Complaint ID` once. | The full extract contains 43,897 unique complaints. |
| FR-02 | BR-01 | Include credit card complaints where `Issue` is `Fees or interest`. For checking and savings accounts, use a documented list of issue and sub-issue combinations. Use `Sub-product` to distinguish checking from savings. | The credit card filter returns 2,356 complaints. Check the account categories against the agreed list before reporting their totals. |
| FR-03 | BR-02 | Show complaint count, untimely count, and untimely response rate by product and sub-issue. Compare each result with all complaints for the same product and date range. Keep the baseline unchanged when only the sub-issue filter changes. | Credit card fees and interest show 56 untimely responses and a 2.38% untimely rate. The baseline for all credit card complaints is 1.92%. |
| FR-04 | BR-03 | Record the complaint type, supporting counts and rate, responsible team, and investigation question for each shortlisted issue. | The Complaints Operations Manager can see why each issue was shortlisted and who should investigate it. |

**Calculation rule** — Count a complaint as untimely when `Timely response?` is `No`. Divide the untimely count by the total complaints in the selected group. If the group has zero complaints, display the rate as unavailable.

## Proposed Specialist Review Queue

| ID | BRD reference | Functional requirement | How to verify |
| --- | --- | --- | --- |
| FR-05 | BR-04 | Show the assigned owner, case status, and resolution due time for each open specialist case. | The team lead can identify who owns each case and when it is due. |
| FR-06 | BR-04 | Flag open cases approaching their due time. Mark a case overdue if it remains open past that time. | An open case past its deadline appears as overdue. A resolved case no longer appears in the open queue. |

Frontline staff already save the details before referral. The specialist team contacts the customer directly and communicates the outcome. The proposed queue adds visibility into deadlines during specialist review.

The specialist team needs to confirm the resolution target, when to flag a case, and whether waiting for customer information affects the due time. The CFPB response flag is used for the analysis report. The proposed queue would use internal case dates and statuses.
