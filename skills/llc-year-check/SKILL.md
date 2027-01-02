---
name: llc-year-check
description: Check what an existing US LLC owes in 2027 (annual reports, NY LLCTA, FinCEN BOI exemption, Pennsylvania Act 122, Form 5472) and where its owner overpays on LegalZoom, ZenBusiness, Bizee, Northwest, doola, or Firstbase renewals.
---

# The yearly check for an LLC you already have (2027)

Ask for the state, the month the LLC was formed, who the registered agent is and what it costs a year, and whether the owner lives outside the US.

1. `check_annual_compliance_cost` with the state, `formation_month` and `current_ra_renewal_usd`: the state's report and tax, when they are due, and what a cheaper agent would save.
2. `check_2027_state_compliance_rules`: confirm whether FinCEN BOI (US-formed LLCs are permanently exempt), NY LLC Transparency Act (US-formed LLCs are exempt; only non-US LLCs registered in NY file), Pennsylvania Act 122 ($7 annual report, dissolution enforcement starting 2027), or California's 2027 tax rule applies.
3. If the owner is renewing with LegalZoom, ZenBusiness, Bizee, Northwest, doola, or Firstbase: `compare_incumbent_alternatives_2027` and `compare_llc_registered_agents` for that state. Count the state's fee for changing agents before calling it a saving.
4. For one owner outside the US: `compare_form_5472_filers`. The form is due when the LLC had a reportable transaction with its owner that year, which includes money the owner put in.
5. For a charge the owner does not recognise, or to leave a service: `leave_formation_service`.

Report what is due and by when first, then what could be saved. If nothing can be saved, say so.

Never tell someone to cancel an agent before the new one is on the state's record. This is price information, not legal or tax advice.
