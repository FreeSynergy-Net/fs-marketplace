# Checklist: fs-marketplace

Idea: marketplace = a test program for product-group members, price and stock, 2D and 3D variants (zero code: Forms + manifest + texts + sample data). Slice M1 = one stock reservation, read and release.

These are the open items for this repo.

- [ ] TP-6: the shop itself (Forms): 2D gallery, product page, member chooser, 3D view, price, stock, seller; sample data (3 shops, 20 products, 2 groups with members). Waits for TP-5 (proposal and agreement modules) and the variants cut; the kinds Product and ProductGroup (extend ResourceSpecification) are PLANNED in fs-module-resource, not built
- [ ] fs-module-resource is not tagged (main 803a5062): pin its tag in scaffold.toml once there is one; until then the blueprint names the sha
- [ ] Check M1 against the real block catalog: the form single-record@1.2.0 of the module and the blocks `detail-page`, `empty-state`, `partial-notice`; the release is a `button` action with `confirm`, and whether `detail-page` has a command slot to put `at` on is open (owner: c2, forms)
- [ ] Sample data: a fixed sample source in fs-module-resource, then replace the `[sample]` block by a `[[sample.set]]` pointing to it
- [ ] fs-blueprint catalog knows the module `resource` and the capability `resource` (owner: c1)
- [ ] The program opens as the command `fs-marketplace`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [x] licence files like the sibling repos (2026-12-15: LICENSE-APACHE/LICENSE-MIT copied)

Prepared with the help of an AI assistant (Claude).
- [ ] The `[[message]]` rows at the end of forms/M1-stock.toml copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (owner: forms)
- [ ] The source scope `urn:fs-sample:single-record@1.3.0:1` and the `[[sample.set]]` make the sample module serve one generated record (title lorem ipsum); once the module resource ships its own sample (StockHold) take its scope and drop the set; a real window asks for a record id, not this urn (owner: resource module / forms)
- [ ] Before the next release or package: the scope `urn:fs-sample:...` hard-wires a sample-only scope into the shipped description. Either a real scope comes back (the module's own sample scope, or the host takes sample scopes from `[[sample.set]]` alone), or the release notes say "sample data only" (3d K1, 16.12.2026)
- [ ] No package yet (16.12.2026): its module repo fs-module-resource has no tag and the tool's blueprint catalog has no module `resource`; and the program capability `resource` is not a key of the interfaces list (the key is `resources`, "What we have and need"; `resource.stock.hold`, `.release`, `.held` are command keys of the module, not the program capability). First steps: (1) settle the program capability (`resources`, or a new key `marketplace` asked of c3) and set it in scaffold.toml; (2) tag fs-module-resource (library, then a service crate, release caller and metainfo.xml as fs-module-table v0.0.3) and add the module `resource` to the catalog; (3) then here: `[contract]` and `[ci]` blocks, `starter_min` 0.7.0, a `release.yml` caller (copy fs-data's, `actions: read`), version bump, CHANGELOG, dry run `fs-blueprint check --repo .` and `package rpm scaffold.toml` at the pinned tool sha (owner: c7)
- [ ] The empty view says why and offers its first step as an action: today text only; no create command fits yet (whiteboard: placing needs a card to place; marketplace and sound: the module is missing).
- [ ] 21.12. Add [contract] and [ci] blocks to scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] 21.12. Check the stock hold form and blocks against the real block catalog (single-record form, detail page, empty state, partial notice); whether the detail page has a command slot for the release button · Owner: forms.
- [ ] 21.12. Goal: one program like classifieds or Amazon · User goal (30.11. evening): a program that users see, with the technology kept in the background, using the data in resources; replaces the earlier view of the marketplace as only a catalogue
- [ ] 21.12. Market contract cards and open questions · market contract draft passed the reviews in several rounds; cards B-1 to B-4, C-1 to C-3, E-1, G-1 to G-3, H-1 and H-2 remain, and questions 14 to 18 are open (decision needed)
- [ ] 21.12. Marketplace needs resource module move · Marketplace needs the resource module move, products with barcodes, and proposals; heaviest, after the others
- [ ] 21.12. Marketplace order: resources offer first, then stock, time, documents · User answer 02.12. (questions 93 and 94): 1 offers and marketplace, 2 stock, 3 time tracking and work planning, 4 documents (offer, invoice, payment note); accounting later, money deliberately last
- [ ] 21.12. Marketplace program as description only · 2D gallery, product page, member chooser, 3D view, price, stock and seller; three shops, twenty products, two groups with members; the 3D part waits
- [ ] 21.12. Marketplace program needs real building · in the queue after the earlier programs
- [ ] 21.12. Marketplace real building · The module-resource is untagged, the window opens with only a lorem line, title keys are missing, and a list view is needed for the description
- [ ] 21.12. No package yet: the module has no tag, the tool's catalog has no module resource, and the program capability resource is not a key · Three steps: settle the program capability key, tag the resource module and add it to the catalog, then the contract, ci blocks and release caller here (starter_min 0.7.0).
- [ ] 21.12. Paid digital features need the store's payment on iOS; physical goods must not use it · market and ERP goods are allowed without in-app purchase
- [ ] 21.12. Pin the module fs-module-resource in scaffold.toml once it has a tag; until then the blueprint names the commit
- [ ] 21.12. Product trait notes · Gtin scope, a shared product source (off import or owner group), scaled refuses offset units, and hold expiry without a stock number
- [ ] 21.12. Program opens as the command fs-marketplace: the starter must start fs-forms-run with this blueprint · Owner: forms.
- [ ] 21.12. Re-check market references on a second run · Read the pages of Kleinanzeigen, Amazon and Sharetribe; later; from leihs, Snipe-IT and LibreBooking (GPL or AGPL) only functions and flows may be taken, no code
- [ ] 21.12. Sample URN scope hard-wired · the sample URN scope is hard-wired and must be fixed before release; changelog note
- [ ] 21.12. Split marketplace step on the 3D component · Split into a 2D gallery, product page, price and stock part, and a later 3D view part
- [ ] 21.12. Test program fs-marketplace on the new shapes · Product-group members, GTIN (global trade item number), price, stock, and 2D and 3D pictures as the second test program
- [ ] 21.12. Text messages in forms/M1-stock.toml copy the texts; delete them when the host reads the text objects · Owner: forms.
- [ ] 21.12. The empty view says why and offers its first step as an action · Today it is text only; no create command fits yet.
- [ ] 21.12. Windows: the release caller builds the x86_64 MSI (data kind), and the smoke test must start it there
- [ ] 21.12. Marketplace like an online classifieds site · A marketplace where shops are groups with their own data; every resource has one stock place that all marketplaces ask; outcomes and tickets are shown instead of star ratings
- [ ] 21.12. Marketplace market edge · committing an intent quantity becomes Stock::hold (code lives in the proposal directory); then the marketplace description
- [ ] 21.12. Test programs, recipes and marketplace · the design is written but not built
