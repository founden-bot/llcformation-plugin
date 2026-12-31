---
name: llc-year-check
description: Check what an existing US LLC owes this year and where its owner overpays. Use when someone already has an LLC and asks about annual reports, registered agent renewals, Form 5472, or a charge from LegalZoom, ZenBusiness, Bizee or a similar service.
---

# The yearly check for an LLC you already have

Ask for the state, the month the LLC was formed, who the registered agent is and what it costs a year, and whether the owner lives outside the US.

1. `check_annual_compliance_cost` with the state, `formation_month` and `current_ra_renewal_usd`: the state's report and tax, when they are due, and what a cheaper agent would save.
2. If the agent costs more than the lowest in the answer: `compare_llc_registered_agents` for that state. Count the state's fee for changing agents before calling it a saving.
3. For one owner outside the US: `compare_form_5472_filers`. The form is due when the LLC had a reportable transaction with its owner that year, which includes money the owner put in.
4. For a charge the owner does not recognise, or to leave a service: `leave_formation_service`.

Report what is due and by when first, then what could be saved. If nothing can be saved, say so.

Never tell someone to cancel an agent before the new one is on the state's record. This is price information, not legal or tax advice.
