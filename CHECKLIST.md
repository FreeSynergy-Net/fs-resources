# Open work – fs-resources

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Allow an offer without a need · An offer cannot exist without a need because the need field is required (need.rs:64-65), but a donation is an offer with no request behind it
- [ ] 21.12. Assignment through directory lookup · Assigning a task to another person's profile goes through the directory lookup, never through anchors
- [ ] 21.12. Build order for resources, then the two front ends · Decided 30.11.: things, rooms and material first (people's time is phase 2, with the safety module); two front ends over one module; first opening on a device with no network request; order as in ALT-ANALYSE-resources.md section 4
- [ ] 21.12. Chain from resource to offer, decision, execution, event ledger, receipt, payment note · Each link a module, joined by workflows; ERP is frontends over these modules
- [ ] 21.12. Decide the current pin pin-gates-e0aa772a (24.11.) · decide whether the pin is still needed (decision needed)
- [ ] 21.12. Donation kinds beyond money · Donations should also cover knowledge and teaching, room and space, loans, compute and storage, and transport, not only money or work
- [ ] 21.12. Donations as an offer without return, with the request as counterpart · Proposal 8e: a donation is an offer without a return, and a request is its counterpart; same module as offers, no own donation module; check the Valueflows standard first (decision needed)
- [ ] 21.12. ERP order · offers and market first, then stock, time tracking, receipts, accounting; money last
- [ ] 21.12. Give offers a price and conditions · An offer stores only need, date, quantity, resource, state and note; cost, storage place and time book are not built, so a marketplace cannot yet show price or terms
- [ ] 21.12. GTIN value object · A checked GTIN value object parses GTIN-8, 12, 13 and 14 at the edge; look for an existing crate first
- [ ] 21.12. Local main of fs-resources is 7 commits behind origin · fast-forward is enough
- [ ] 21.12. Lock and confirm for resources (R0) · a resource holds a lock with an until time and gets an idempotent confirm(key) that replaces the earlier "provisional lock with deadline" card; not in the program repo, moves after R1
- [ ] 21.12. Microkernel: resources become their own packages (icons for programs and toolbars, fonts, colour variables, animation, sound); a theme is a set of references, each part swappable; the installer offers sets
- [ ] 21.12. ObjectId Default uses must be removed · ObjectId Default is used in fs-resources offers.rs:131 and fs-messenger draft_data.rs:15-19
- [ ] 21.12. One offer object with conditions (free, rent, sell, exchange) instead of separate shop and donation records · Price zero is gift, price per time is rent, one price with ownership change is sale; the counterpart is a need
- [ ] 21.12. Privacy rules carried over in extraction · A person's capacity and allocations are only theirs; groups see rounded totals; a shop's stock is public to buyers as availability only
- [ ] 21.12. Quantities too small in the contract · the resources contract counts in 32-bit integers; stock in kilograms or litres needs appended measure fields
- [ ] 21.12. Rating of a process or a good still open · Whether a transaction or an item may be rated is open (user question 108) (decision needed)
- [ ] 21.12. Re-analyse the old resources program and move offers onto the new base with its tests · Then frontends over forms, researched by a helper
- [ ] 21.12. Reservation shape moved, not rewritten · The existing reservation shape and booking code are moved in the extraction
- [ ] 21.12. Resource record points to a thing id; place and owner belong only to the thing, so there is one truth · Contract change in the resources interface.
- [ ] 21.12. Resources contract is released; stock and offer shapes · The resources contract already follows valueflows; the stock module implements it; product maps to resource specification with GTIN vocabulary; the market offer must be one shape, not a third offer (decision needed)
- [ ] 21.12. Resources program (list entry) · Listed as "resources" in the program list without detail; the detailed plan is in the cards below
- [ ] 21.12. Shop as a group; marketplace as directory over server or peer-to-peer; processes run through decisions into tasks and calendars; payment only as a connection point
- [ ] 21.12. Stock asked at source, reservation atomic · the proposal never stores availability; each marketplace asks the seller's resource module, which reserves atomically
- [ ] 21.12. Resources for donations: rent out or sell · Resources play a role in donations: they can be rented or sold; resources were also planned as the base for ERP, projects and democracy
