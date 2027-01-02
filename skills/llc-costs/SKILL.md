---
name: llc-costs
description: Answer what a US LLC or C-corp costs in 2027, which state or formation service is cheapest, whether BOI or the NY LLC Transparency Act applies, which US virtual mailbox passes bank KYC, and how an owner outside the US sets one up.
---

# What a US LLC costs (2027)

The `llcformation` server returns state fees read on official pages and service prices read on each service's own page. It is read-only and needs no account.

## Two facts change the answer

- **The state.** For someone who works from home in the US, that is usually their own state.
- **Whether the owner has a US Social Security number.** Without one, several services do not get the EIN, and a foreign-owned LLC can owe Form 5472.

If one is missing, answer with what you have and say what you assumed.

## Which tool

- "I want to start an LLC": `start_an_llc`
- One state's fees: `get_state_llc_cost`. Two states: `compare_two_states`. Cheapest of all: `get_cheapest_llc_states`
- A home state against Wyoming or Delaware: `compare_home_state_vs_wyoming_llc`
- Every service in one state: `compare_formation_services` (set `has_ssn`, and `country` for an owner abroad)
- Live filing site outages (Wyoming WyoBiz, Florida Sunbiz, IRS EIN, IRS IRIS): `check_january_2027_filing_status`
- 2027 BOI exemption, New York LLC Transparency Act (NY LLCTA), Pennsylvania Act 122 ($7 annual report), and California $400 first-year tax: `check_2027_state_compliance_rules`
- An owner outside the US: `build_non_us_founder_llc_stack`, `check_llc_banking_mailbox_stack`, then `compare_form_5472_filers`
- A registered agent or a US virtual mailbox on its own, plus bank KYC address acceptance: `compare_llc_registered_agents`, `compare_virtual_mailbox_annual_cost`, `check_bank_kyc_address_risk`
- Better value than LegalZoom, ZenBusiness, Bizee, Northwest, doola, or Firstbase in 2027: `compare_incumbent_alternatives_2027`
- How long it takes, or whether a name is free: `get_state_filing_time`, `check_llc_name`
- S-corp tax treatment: `calculate_llc_vs_scorp_savings`

## In the answer

- Give the first year and each year after. A low first price often renews higher.
- Pass on `state_notice` when it is there: it says a state's filing office is closed or offline today.
- Never claim a US virtual mailbox or CMRA passes US bank KYC as an operating address; cite the exact home-address vs CMRA policy returned by the tool.
- Say "not confirmed" where the tool does. Never fill in missing state fees from memory.
- This is price and filing-rule information from official pages, not legal or tax advice.
