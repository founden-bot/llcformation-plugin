---
name: llc-costs
description: Answer what a US LLC or C-corp costs, which state or formation service is cheapest, and how an owner outside the US sets one up. Use when someone asks about forming an LLC, state filing fees, registered agents, an EIN without an SSN, or Form 5472.
---

# What a US LLC costs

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
- An owner outside the US: `build_non_us_founder_llc_stack`, then `compare_form_5472_filers`
- A registered agent or a US address on its own: `compare_llc_registered_agents`, `compare_virtual_mailbox_annual_cost`
- How long it takes, or whether a name is free: `get_state_filing_time`, `check_llc_name`
- S-corp tax treatment: `calculate_llc_vs_scorp_savings`

## In the answer

- Give the first year and each year after. A low first price often renews higher.
- Pass on `state_notice` when it is there: it says a state's filing office is closed or offline today.
- Say "not confirmed" where the tool does. Never fill in a fee from memory.
- Link the llcformation.cc page the tool returned, so the person can check the figure and order from there.
- This is price information, not legal or tax advice.
