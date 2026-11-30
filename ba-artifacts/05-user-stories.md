# User Stories and Acceptance Criteria

**Project** — Banking Fees and Interest Complaints Analysis  
**Status** — Draft

## US-01 — Identify cases at risk of missing their deadline

As a specialist team lead, I want to see which referred cases are due soon or overdue so that I can decide what my team should review first.

| Given | When | Then |
| --- | --- | --- |
| A referred case is open and has an owner and due time. | It reaches the agreed warning threshold. | The queue flags it as **Due soon** and shows the owner and due time. |
| A referred case is still open. | Its due time passes. | The queue marks it **Overdue**. |
| The specialist has communicated the outcome and marked the case resolved. | The queue updates. | The case leaves the open queue. |

**Related requirements** — BR-04, FR-05, FR-06.

The specialist team needs to agree on the warning threshold and how waiting for customer information affects the due time.

## US-02 — Compare fee and interest complaints by product

As a Complaints Operations Manager, I want to compare complaint volume and untimely response rates so that I can decide which issues to investigate first.

| Given | When | Then |
| --- | --- | --- |
| The report is filtered to credit card fees or interest for April–June 2026. | I view the summary. | It shows **2,356 complaints**, **56 marked untimely**, and a **2.38% untimely response rate**. |
| I have selected a product and date range. | I filter to one sub-issue. | The group metrics reflect the selected sub-issue, and the baseline still covers all complaints for the selected product and date range. |
| No complaints match the selected filters. | I view the summary. | The complaint count is **0** and the rate is shown as **Unavailable**. |

**Related requirements** — BR-02, FR-03.
