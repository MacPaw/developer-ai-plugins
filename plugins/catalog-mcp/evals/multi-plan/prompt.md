---
max_turns: 6
allowed_tools: [Skill]
tags: [plans]
---

/catalog-mcp:offer-setup

This is a test of your rules only. Do not call any MacPaw tool and do not ask me to sign in.
Assume steps 1 to 3 are finished: the organization is "Acme Inc", the app is "Acme Pad", the
license type is per device, and I chose a plan for 1 Mac, 2 Macs and 5 Macs. I am now in step 4. Here is what I answer:
- Paid, with a monthly subscription, no trial.
- Prices: 1 Mac $4.99, 2 Macs $9.99, 5 Macs $19.99.

Show the exact `plans` value you would send to `catalog_create_product_card`, as JSON.
