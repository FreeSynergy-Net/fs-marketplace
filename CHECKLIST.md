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

- [ ] 19.12. Not released (needs real building): the module resource (fs-module-resource) has no tag and no release, so the program cannot name a released module; the capability `resource` and the module `resource` need checking in the blueprint catalog of fs-tool-release.

- [ ] 19.12. When the module is released and in the channel: pin it, regenerate with fs-blueprint, release like fs-draw 0.0.4 (working version, not tried).
