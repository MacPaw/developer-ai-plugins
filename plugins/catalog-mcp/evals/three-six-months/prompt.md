---
max_turns: 6
allowed_tools: [Skill]
tags: [offerings,interval]
---

/catalog-mcp:offer-setup

This is a test of your rules only. Do not call any MacPaw tool and do not ask me to sign in.
Assume steps 1 to 3 are finished: the organization is "Acme Inc", the app is "Acme Pad", the
license type is per device, and I chose a plan for 3 Macs. I am now in step 4. Here is what I answer:
- Paid, with these ways to pay: a subscription every 3 months at $24.99, a subscription every 6 months at $44.99, and a yearly subscription at $79.99.
- Yes for the trial of the 3-month subscription, no for the others.

Show the exact `plans` value you would send to `catalog_create_product_card`, as JSON.
