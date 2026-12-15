# Responsible AI at AuditMD

How the AI in [AuditMD](https://auditmd.org) is designed: what it does, what it does not do and the rules we follow.

> **Stage notice.** AuditMD is at the idea stage and the company is not yet registered. The product is being designed and is not available for use. Everything below describes current plans and may change. Nothing here is medical, legal or billing advice.

## What the AI does

Nine AI agents each read the whole hospital record from their own angle.

| No. | Agent | What it does |
| --- | --- | --- |
| 1 | Record reader | Gathers every entry from the hospital's electronic records into one timeline, nurses' free text included |
| 2 | Pharmacy auditor | Checks each order: dose for weight, age and kidney function, interactions, duplicates, and allergies noted anywhere in the record |
| 3 | Guideline auditor | Compares treatment with current guidelines, such as NICE and national protocols, and with FDA or EMA drug labels, and cites the exact clause |
| 4 | Contradiction finder | Finds where the doctor writes one thing, the nurse another and the lab shows a third |
| 5 | Billing documentation | Checks that admission, length of stay and procedures are justified, and that diagnoses and complications are fully coded |
| 6 | Appeals writer | When a payer has already refused, drafts an appeal with quotes from the record and the guideline |
| 7 | Reviewer | A separate model checks every finding of the others: is it really in the record, is the guideline quoted correctly |
| 8 | Prioritiser | Sorts findings into what the doctor on duty should see now and what goes into the weekly report |
| 9 | Quality analyst | Reports to management: typical errors by department, trends and topics for staff training |

What the reviewer cannot confirm against the source is dropped. We aim for fewer alerts, each one checked, rather than many alerts.

## What the AI does not do

- It never changes an order or a record.
- It does not decide. It suggests.
- It does not replace a clinical pharmacist, a quality doctor or a coding specialist.
- It does not give medical, legal or billing advice.
- It does not start with live alerts at the bedside. The first version is a retrospective audit of patients who have already been discharged, so it does not touch ongoing treatment. Alerts during a stay may come later, and only after the medical device certification they may require.

## Who decides

**AuditMD suggests, a person decides.** Every finding goes to the right specialist: a clinical pharmacist for medicines, a quality doctor for care, a coding specialist for billing. They accept or reject it, and that decision is final.

## Data and consent

- Health data is a special category of personal data under the GDPR and protected health information under HIPAA in the US.
- The plan: data processing agreements with each hospital and with model providers, de-identified data wherever the task allows, and deployment inside the hospital's own secure cloud where possible.
- Commercial use of some clinical guidelines and drug databases requires a licence. AuditMD will use them only on their licence terms.
- A finding about an error is a document that may later matter in a dispute. How findings are stored will be agreed with each hospital's lawyers.
- The AuditMD website collects no patient data. Please do not send patient information through the website, by email or in this repository.

## Rules we are building for

- Regulation (EU) 2017/745 on medical devices (MDR)
- FDA guidance on clinical decision support software (updated January 2026)
- MHRA rules in the UK
- Regulation (EU) 2016/679 (GDPR)
- HIPAA in the US

Software that supports clinical decisions can be regulated as a medical device. That is one reason AuditMD starts with retrospective audit and reports for quality teams rather than alerts at the bedside. How each function is classified will be assessed with regulatory specialists before it is used.

## Contact

Questions, corrections or ideas: open an issue in this repository, or write to [hello@auditmd.org](mailto:hello@auditmd.org). Please never include real patient data.

## Licence

This text is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You may share and adapt it with attribution to AuditMD.
