# Dan Payne

**Security, automation and reliability** · Chicago, Illinois

I build tools that trace security exposure, catch silent automation failures and test how systems behave under load.

My background shapes how I approach software. A campaign can record 100 submissions and a CRM can show 100 rows while three people never make it through. I want to know which three, where the trail ends and what the available records can actually prove.

## Selected work

| Project | Question | Verification |
| --- | --- | --- |
| [Firebreak Map](https://github.com/DanielAPayne/firebreak-map#readme) | What access might survive a key rotation? | [![Python CI](https://github.com/DanielAPayne/firebreak-map/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/DanielAPayne/firebreak-map/actions/workflows/ci.yml) |
| [Inventory Reservation API](https://github.com/DanielAPayne/inventory-reservation-api#readme) | Can two buyers reserve the last unit? | [![PostgreSQL](https://github.com/DanielAPayne/inventory-reservation-api/actions/workflows/verify.yml/badge.svg?branch=main)](https://github.com/DanielAPayne/inventory-reservation-api/actions/workflows/verify.yml) |
| [Lead Delivery Audit](https://github.com/DanielAPayne/lead-delivery-audit#readme) | Which submissions went missing when totals matched? | [![Node CI](https://github.com/DanielAPayne/lead-delivery-audit/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/DanielAPayne/lead-delivery-audit/actions/workflows/test.yml) |
| [Find Your Funds](https://github.com/DanielAPayne/FindYourFunds#readme) | Can an older tab restore records someone cleared? | [![Tracker CI](https://github.com/DanielAPayne/FindYourFunds/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/DanielAPayne/FindYourFunds/actions/workflows/ci.yml) |
| [Run Plan Demo](https://github.com/DanielAPayne/run-plan-demo#readme) | Why did a monitor send about 1,466 false recovery alerts? | [Incident report](https://github.com/DanielAPayne/run-plan-demo/blob/main/reports/REPORT_2026-11-11.md) |
| [Edge Factory](https://github.com/DanielAPayne/edge-factory-showcase#readme) | When should a profitable simulation be rejected? | [34 local checks](https://github.com/DanielAPayne/edge-factory-showcase/blob/main/smoke_test.py) |

## Two decisions worth inspecting

**Treat missing evidence as unknown.** [Firebreak Map](https://github.com/DanielAPayne/firebreak-map#readme) carries permission errors into the containment plan. A responder can see where the tool lacked access before trusting an empty result.

**Test the explanation.** In the [reservation API](https://github.com/DanielAPayne/inventory-reservation-api#proof-the-lock-matters), removing the database lock allowed 105 reservations against 100 units in a manual test. With the lock, [the automated run](https://github.com/DanielAPayne/inventory-reservation-api/actions/runs/44828390146) recorded 100 reservations and 900 conflicts. The trade-off is that buyers of the same item wait on one another.

## How I work

I define the problem and acceptance criteria and use AI coding agents for implementation, testing and documentation. The project notes distinguish controlled experiments, regression tests and observed incidents so readers can judge what each result supports.

## Contact

For work or collaboration email entire-apples.9a@icloud.com or, [open a public inquiry](https://github.com/DanielAPayne/DanielAPayne/issues/new?title=Professional%20inquiry) with a short description and a public way to reach you. Keep personal data, credentials and incident details out of public issues.
