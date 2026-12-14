# Q3 2026 outbound email reply labels

| Label | Meaning |
| --- | --- |
| ready to talk | Requests pricing, seat information, a quote, an order form, a paid upgrade, a contract, or a buying conversation. A direct pricing request counts even when the sender is comparing vendors. |
| curious | Asks exploratory product questions about features such as SSO, permissions, Jira integration, data residency, or imports. Includes evaluating, comparing, or trialling tools without asking to take a purchasing step. |
| not now | Expresses interest but defers because of budget, organizational changes, planning cycles, or satisfaction with the free plan for now. |
| wrong person | Refers the sender to procurement, IT, engineering, operations, or another decision-maker. |
| not interested | Declines, has chosen a competitor, requests removal, or seeks student discounts or student-access pricing from a university or K–12 domain. |
| out of office | Sends an automated reply, absence notice, or unmonitored-mailbox notice without buying intent. |

## Classification approach

The OpenRouter model `meta/muse-ember-1.1:free` evaluated each of the 840 reply bodies alongside the sender's domain type. Requests contained 20 replies and used a structured JSON schema. Each result contains one label, the model's own confidence score from 0 to 1, and a short reason grounded in the reply. The confidence scores are uncalibrated model assessments.

The CSV retains the reply and account IDs from the source export. Validation checked exact coverage from `RPL-0001` through `RPL-0840`, account-ID mapping, label values, confidence bounds, and reason format. Manual review covered pricing requests, referrals, school-domain student discounts, competitor decisions, product evaluation, postponements, and absence notices.

The run completed 42 initial batches and one 20-reply recheck. The recheck corrected two seat-discount requests. All 37 manually reviewed replies matched the label definitions and had reasons grounded in their replies after these corrections.
