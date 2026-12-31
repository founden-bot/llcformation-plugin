# LLCformation.cc plugin

Ask what a US LLC really costs before you pay for one. The plugin gives Cursor, Grok and Claude the same figures as [llcformation.cc](https://llcformation.cc): each state's fees read on official pages, and each formation service's price read on its own page, added up for the first year, each year after and five years.

Read-only. No account, no key.

## Try asking

- "What does an LLC in Delaware cost in the first year and each year after?"
- "I live in Germany and have no Social Security number. Which services can set up my US LLC, and what do they cost over five years?"
- "I work from home in California. Does a Wyoming LLC save me money?"
- "Which registered agent is cheapest over five years in Texas, with the state's fee for changing agents?"
- "How long does Colorado take to approve an LLC, and is the name Blue Heron Studio free there?"
- "LegalZoom charged me $249. What is that for, and how do I leave?"

## Connect

| Where | How |
| --- | --- |
| Cursor | Install this plugin, or add the MCP server `https://llcformation.cc/api/mcp/cursor` |
| Grok | Add a custom connector: `https://llcformation.cc/api/mcp/grok`, no sign-in |
| Claude | Add a custom connector: `https://llcformation.cc/api/mcp/claude`, no sign-in ([how](https://llcformation.cc/claude-connector)) |
| Claude Code | `/plugin install llcformation --marketplace founden-bot/llcformation-plugin` |

Streamable HTTP, read-only.

## Tools

The Cursor and Grok addresses carry these 16:

| Tool | What it answers |
| --- | --- |
| `start_an_llc` | Up to four services that file an LLC in one state, each with its full total and the page to order from |
| `compare_formation_services` | Every service priced for one state: due at formation, year one, each year after, five years, and whether it gets an EIN without an SSN |
| `get_state_llc_cost` | One state's filing fee, yearly report and minimum tax, in the state's own words |
| `get_cheapest_llc_states` | The cheapest states over one year and five |
| `compare_two_states` | Two states side by side |
| `compare_home_state_vs_wyoming_llc` | Whether an out-of-state LLC saves money or means paying twice |
| `compare_llc_registered_agents` | Agents sold on their own, with the state's fee for changing |
| `compare_virtual_mailbox_annual_cost` | US mailboxes for the mail you really get, scans and forwarding included |
| `build_non_us_founder_llc_stack` | State, service, address and account for an owner outside the US |
| `compare_form_5472_filers` | Who files the yearly form a foreign-owned LLC can owe, and what they charge |
| `calculate_llc_vs_scorp_savings` | Whether S-corp tax treatment saves money at a given profit |
| `check_annual_compliance_cost` | What keeping an LLC costs each year in one state |
| `get_state_filing_time` | How long a state takes now, and what faster review costs |
| `check_llc_name` | Whether a name is taken: looked up live in Colorado, New York, Oregon, Pennsylvania and Texas |
| `get_formation_deals` | Discounts that hold today |
| `leave_formation_service` | How to leave a service, and what a charge on your card is |

## Two skills

- `llc-costs`: which tool answers which question, and what a complete answer holds.
- `llc-year-check`: what an LLC you already have owes this year, and what you could stop overpaying.

## Good to know

- LLCformation.cc compares. It files nothing, and it is not a law firm, an accountant or a registered agent.
- A fee the site has not confirmed on an official page is given as not confirmed, and is left out of every total.
- Some of the links are from our partners. We might earn a commission if you click one.
- [Privacy](https://llcformation.cc/legal/privacy) · [Terms](https://llcformation.cc/legal/terms) · hello@llcformation.cc

Run by O-mega Enterprise, Inc. MIT license.
