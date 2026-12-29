# Northbridge Logistics: 12 Month Security Awareness Program

 A security awareness program that targets invoice fraud, password reuse and customer data mishandling across an 800 person logistics company.

## The business problem

Northbridge has 800 staff across head office, warehouses and remote sales. It handles regulated customer data, has faced recent invoice fraud attempts, and two staff reused passwords after a breach. Leadership wants fewer incidents within 12 months, with a security team too small to run a heavy program.

## Approach 

Every part of the program traces back to a real risk, so nothing is training for its own sake.

| Risk | Who is exposed | Target behaviour (Proposed target) | How it is measured |
| --- | --- | --- | --- |
| Invoice fraud | Finance and procurement | 90% of payment changes verified by call back and a second approver by month 6 | Monthly finance sample audit |
| Password reuse | All staff | 95% multi factor coverage and 75% fewer reused or breached passwords by month 6 | Identity system reports |
| Customer data mishandling | Head office, warehouse, remote sales | 30% fewer human error incidents and 90% reported within 24 hours by month 12 | Incident log |

## Program documents

This repository contains the four documents that make up the security awareness program. Select a title to open it.

| Document | What it covers |
| :---: | :---: |
| [Program Strategy](./01_Program_Strategy.md) | Priority risks, target audiences, objectives and accountability |
| [Delivery Plan](./02_Delivery_Plan.md) | Training methods, onboarding, phishing simulations and incident reporting |
| [Metrics and Reporting](./03_Metrics_and_Reporting.md) | Performance measures, leadership reporting, program reviews and limitations |
| [Annual Calendar](./04_Annual_Calendar.md) | Monthly activities and assigned owners |

## The design decisions 
1. **Measure behaviour, not completion.** Six metrics cover reach, behaviour and outcomes, each with a calculation, data source, owner and baseline comparison. Completion proves reach. Verified payments and faster reporting prove risk is falling.
2. **Design for the warehouse, not just the office.** Warehouse staff touch customer data daily but rarely use email, so they get 10 minute supervisor led toolbox talks and QR code reporting instead of online modules and phishing clicks.
3. **Make reporting safe.** A no blame route, group level simulation results and recognition for good catches, so people report mistakes early instead of hiding them. A rising report rate is treated as progress, and the report explains why incident counts may look worse before they improve.
4. **Fit the team that has to run it.** Ownership sits with the people who control the evidence (Finance Controller, IT Security Lead, Data Protection Contact), and the calendar is paced for a security team of about three.
5. **Be honest about limits.** No baseline exists, so every target is labelled a planning choice, and leadership reports state limitations and the decisions needed from them.

## What this demonstrates

1. Translating scenario facts into prioritised human risks and measurable objectives
2. Role based training design for different audiences, including frontline staff
3. Metrics and leadership reporting that connect security activity to business risk
4. Governance thinking: sponsorship, ownership, quarterly reviews and a continuous improvement loop
5. Alignment with recognised practice, including ISO/IEC 27001:2022 control 6.3 and NIST SP 800-50

## References

1. GRC206 course material, *Designing a Security Awareness Program* (slides), and GRC206 Assignment Handout, *Design a Security Awareness Program* (Northbridge Logistics scenario).
2. ISO/IEC 27001:2022, Annex A, control 6.3, information security awareness, education and training.
3. NIST Special Publication 800-50, *Building an Information Technology Security Awareness and Training Program*.
4. NIST Special Publication 800-63B, *Digital Identity Guidelines: Authentication and Lifecycle Management* (guidance on screening passwords against breached lists).
5. UK National Cyber Security Centre, *Phishing attacks: dealing with suspicious messages* and *Phishing attacks: defending your organisation*.

## Author

**Omotayo Akinola**, GRC Analyst. 
