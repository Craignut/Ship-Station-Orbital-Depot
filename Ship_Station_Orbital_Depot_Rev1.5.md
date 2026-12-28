# Ship Station — Orbital Depot Paper, Rev 1.5

> **Published Rev 1.5 (28 Dec 2026)** — `Craignut/Ship-Station-Orbital-Depot`.
>
> Ship Station — Orbital Depot Rev 1.5 is published on 28 Dec 2026 in `Craignut/Ship-Station-Orbital-Depot`, as Markdown and PDF. Published Ship Station — Orbital Depot Rev 1.4 (26 Dec 2026, Block 2, 1,500 t) remains archived in `Craignut/starship-station` so existing links stay valid. Working baseline, not locked.
>
> **Update 27 Dec 2026, 2:47 PM AEDT — included in published Rev 1.5 (28 Dec 2026).** Craig Hoenderop's architecture revision (§3.7.10): the factory standard Starship nose cone is retained and the split nose cone is deleted for Ship Station; both solar rolls and all five 3 + 2 × 1 kW compressors are stowed inside the 8.0 m payload bay on the forward bulkhead deck; the rolls deploy through the leeward Pez slot in letterbox orientation and are swung to the rear third of the barrel by twin C-arms. Booster Station Rev 1.7 is untouched (Booster has no cargo bay and keeps its jettisonable split nose cone). Allen's thermal check of the closed factory nose cone and the internal payload-bay compressors is recorded in §3.7.10.

> **Update 28 Dec 2026, 12:04 PM AEDT — included in published Rev 1.5 (28 Dec 2026).** Added §3.7.11, the locked 28 Dec 2026 baseline: solid integral 8.0 m ID / 9.0 m OD 304L payload bay with two opposed Ø0.850 m bores and flush hinged 2.0 mm 304L porthole covers; single aft (−Z) hinge orientation; flat end bulkhead with Ø60 mm contact roller (hemispherical nose dome deleted); single fixed-length 3.90 m Tr48×8 lead screw with the drive under the bedplate; and the Option 1 aft-end 90° gate swing toward +X windward. The three locked 28 Dec 2026 CAD renders are embedded in the Figures section. The Allen 3.26 kN vs Tsiolkovsky 6.45 kN ascent pin-load reconciliation stays OPEN.

**CONCEPT — not SpaceX hardware**

**Craig Hoenderop** | Ship Station — Orbital Depot, Rev 1.5 (28 Dec 2026, AEDT). **Published Rev 1.5 (28 Dec 2026)** in `Craignut/Ship-Station-Orbital-Depot`. Working baseline, not locked.

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

**Revision note (Rev 1.5, 26 Dec 2026, AEDT).** **Update (26 Dec 2026, 5:57 PM AEDT):** the eclipse / shadow-only (dark side of Earth) refueling rule is **LOCKED (Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT)** (§7.3, §8.6, §10.2). Rev 1.5 starts from published Ship Station — Orbital Depot Rev 1.4 (26 Dec 2026) and is published as Rev 1.5 on 28 Dec 2026. Changes against Rev 1.4:

- **Vehicle basis switched to Block 3 / V3 with the split nose cone (Decision-Log Entry 013, 26 Dec 2026, 11:00–11:01 AM AEDT).** Craig Hoenderop's direction: "We're at Block 3 now." The depot is now a Starship Block 3 Ship (Starship V3), propellant load **1,600 t** (PUBLISHED, SpaceX Starship specifications page, which lists a 1,600 t propellant capacity; Rev 1.4 §1.1 and §1.2 record that the 1,600 t figure is labelled Block 3). On 26 Dec 2026, on the voice call, Craig Hoenderop chose **V3** for the Ship Station column. The Block 2 (Ship 33 class, 1,500 t) basis of Rev 1.4 is kept below as labelled history.
- **Split nose cone (Entries 013–015).** The single one-piece jettisoned nose cap is replaced by a **split nose cone**: two separating fairing halves, both of which must clear completely before the solar arrays deploy (Entry 013). The solar arrays stay **twin roll-out solar-array blankets** (Entry 015, 11:35 AM AEDT, fleet commonality with Booster Station), which supersedes the short-lived sectional-panel call of Entry 014 (11:33 AM AEDT). **The split nose cone is used only to release the twin roll-out solar-array blankets. It is not used for propellant docking or propellant transfer.** Docking and transfer use the leeward interface (§7.2).
- **Propellant split recomputed (§1.2).** 1,600 t at the Rev 1.4 ratio 1,170 t / 330 t = 3.54545... : 1 (78 % / 22 %) gives **1,248 t LOX + 352 t LCH4** (DERIVED). This equals the Nov 2026 paper's 1,248 t / 352 t split, which Rev 1.4 did not use because Rev 1.4 was on the Block 2 basis.
- **Fill counts recomputed (§5).** At 100 t per tanker (ASSUMED): zero boil-off **16 visits**; passive MLI (0.60 t/day) **17 visits** at the 6-day cadence and **17 visits** at the 2-day cadence (DERIVED).
- **Propellant transfer and Mars refueling (§6.4, §7, §8.6).** The nine gaps from the 26 Dec 2026 Mars-refueling audit are addressed: Block 3 paper basis; visiting Ship arrival state; transfer hardware; transfer performance; operating rule; docked thermal and attitude; bulk Mars supply architecture; long-hold readiness; leeward clearance. The leeward docking and QD architecture is written from the Block 3 published docking-interface sources and the v2 Block 3 render scene. Booster Station's pressure-fed, eclipse / shadow-only, 0.25 m bore transfer rule is carried as the Ship Station baseline. The eclipse / shadow-only (dark side of Earth) refueling rule is now **LOCKED (Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT)**: "No, stay in the dark side of the earth for refueling." The pressure-fed method and 0.25 m bore stay [PROVISIONAL / ASSUMED]. Hardware values that are not verified stay UNKNOWN.
- **Cost figures that depend on the load (§6)** are recomputed on 1,600 t and 1,927,901 L where the Rev 1.4 figure was on 1,500 t and 1,807,407 L. Figures that depend only on the 0.60 t/day passive rate and the delivered value per tonne are unchanged.
- **Language and labels.** Two historical verb uses in the Rev 1.0 revision note are changed to "adding" under the 26 Dec 2026 language rule. Rev 1.4's evidence labels (PUBLISHED, PUBLISHED (secondary report), DERIVED, ASSUMED, UNKNOWN) are kept. The status tag [PROVISIONAL / ASSUMED] marks a provisional baseline carried for Craig Hoenderop's decision; it is not a new evidence class. LOCKED marks an item Craig Hoenderop has locked; it is a decision status, not a new evidence class.
- **Figures.** The three Rev 1.4 figures at the end show the Block 2 basis and are kept as published history. No Rev 1.5 Block 3 figure sheet is made in this draft. The local v2 Block 3 orbit-and-deployment clip is referenced, not embedded.

**Rev 1.4 text follows, kept as published history unless a Rev 1.5 note says otherwise.**

**Revision note (Rev 1.4, 26 Dec 2026, AEDT).** Rev 1.4 corrects the Ship Station orbital depot paper Rev 1.3 (24 Dec 2026, published on `Craignut/starship-station` as `Ship_Station_Paper_Draft_Rev1.3.md`) and its scrubbed local copy of 25 Dec 2026, against the overnight audit of 25 Dec 2026. Rev 1.4 is published on 26 Dec 2026; it is not locked. Changes against Rev 1.3:

- **Vehicle and variant basis (D1, D2):** this paper is the **Ship Station orbital-depot variant**: a Starship Block 2 Ship (Ship 33 class), 9 m × 52.1 m (PUBLISHED diameter; PUBLISHED (secondary report) height), 1,500 t propellant (PUBLISHED (secondary report), Block 2), 161 ± 3.6 t dry (PUBLISHED (secondary report), weak source). It stays on orbit, releases its nose cap to deploy the solar-array wings, and does not re-enter. The Ship Station active-cooling paper (Rev 1.8, 26 Dec 2026, `Craignut/Starship-Active-Cooling`) is a **separate Ship Station variant**: Ship 39 (Starship V3) hardware with a V4 windward cooled area, which re-enters with a full-wrap tiled nose cap and the PEZ dispenser aboard. The Sodium Chill Hull studies state a 52 m Ship. The three bases are stated side by side here and are not merged. Whether one vehicle basis should be used across all Ship Station papers is open for Craig Hoenderop's decision.
- **Brands and names (D3, D6, Sagan 1, VIKI 54, 58, 64):** the roll-out solar-array supplier name left in cited file names is replaced by the generic class. "SpaceX" and "NASA" are restored where the 25 Dec 2026 scrub had replaced those source names with generic descriptions (the scrubbed wording is not repeated here). "Musk" is written "Elon Musk". The broken phrase "NASA/Converter Source Phase I" is restored to "NASA Phase I". Source URLs are kept as identifiers.
- **Header (D4):** "CONCEPT — not SpaceX hardware" is placed directly under the title. The byline is "Craig Hoenderop".
- **Sections 4, 5 and 7 written (D9, Tsiolkovsky D-1, D-3):** Section 4 (bare Ship baseline) and Section 5 (fill counts) are written from figures already stated in this paper and in the Ship Station rows of the MLI-Boiloff-Study never-fills comparison (file 04 Rev 1.9); the visit counts were recomputed for Rev 1.4 and match. Section 7 (propellant transfer) is written with the Ship Station transfer method, line bore, docking interface, seal and transfer duration stated as UNKNOWN. The Booster Station transfer rule (pressure-fed, eclipse / shadow-only, 0.25 m bore) is noted only as a separate Booster-only reference, not carried over, because this paper's scope excludes Booster Station transfer rules and no Ship Station transfer decision is on record. Whether it applies to Ship Station is open for Craig Hoenderop's decision.
- **Booster Station comparison cost (D8):** the Booster Station comparison is aligned with published Booster Station Rev 1.6, which books passive boil-off on the 3,650 t load at 0.89 t/day as **$10,973/day** (Scenario A, $45M), **$21,945/day** (Scenario B, $90M) and **$878/day** (Scenario C, $3.6M), the station's own launch amortised once over its load (DERIVED). Ship Station on the same basis is $18,000/day, $36,000/day and $1,440/day (DERIVED). The Rev 1.3 figure (roughly US$828,000/day, 1 Dec 2026 basis, 0.92 t/day) and the delivered-orbit-fuel value of the Booster loss (US$801,000/day at US$900,000/t, 0.89 t/day) are kept only as labelled history / different-basis notes, not as the current Booster comparison.
- **Orbit-insertion closure (Tsiolkovsky D-2):** restated as UNKNOWN, a stack-level item; no Ship Station ascent computation exists.
- **PEZ dispenser (Tsiolkovsky D-4):** the scope line now says the PEZ dispenser is not stated as removed; only its mass is not separately booked.
- **Renders (D5, Bonestell):** the four 24 Dec 2026 active-cooling renders embedded in Rev 1.3 show superseded active-cooling geometry, and one caption called that geometry the "working baseline". They are removed from Rev 1.4. On 26 Dec 2026 three depot-specific deterministic Blender bpy renders of the Ship Station orbital depot (Rev 1.4) were made and are embedded at the end of this paper, in sheet order 01 to 03, in the section "Figures (Orbital Depot Rev 1.4, deterministic Blender `bpy`)". They are not locked.
- **Labels (D7, VIKI 66, 67):** provenance labels are limited to PUBLISHED, DERIVED, ASSUMED and UNKNOWN. Rev 1.3 used a separate tag for secondary public reports; here those are written PUBLISHED (secondary report), so the source class stays visible. ASSUMED (engineering estimate) is written ASSUMED (engineering estimate). Figure lines that carried no label now carry one, placed on the figure or, for tables without a label column, in a label note directly above or below the table; design inputs are labelled by their own source class, not bulk-labelled DERIVED. The two conditional YES verdicts (§3.6 gate 14 and the tanker docking corridor) are written UNKNOWN with the condition stated. Gate verdicts YES / NO are kept as verdicts, as in Booster Station Rev 1.6.
- **Scrub grammar and repeats (D6, Sagan 5):** the repeated Rev 1.0 revision note is reduced to one copy, the escaped backticks and the private diagram path are removed, and the citation of the 1 Dec 2026 Booster paper now points to `Craignut/starship-papers`, the archive kept for old links.
- **Cost bottom line:** a cost bottom line box is added after the Headline. Text cleanup: the garbled brands sentence in this note is rewritten, and the payload-satellite brand left in §8.5 item 6 is replaced by the generic class. Prior-art, stay-in-lane and design-rules headings requested by the compliance audit are not added, because their required content is not specified in the findings.

No Rev 1.3 engineering figure is changed, except the Booster Station comparison value in D8, which is updated to the published Booster Station Rev 1.6 basis and keeps the old figure as history.

**Rev 1.3 (24 Dec 2026, AEDT): working baseline awaiting Craig Hoenderop's sign-off to lock.** Reframed the 1-month (31-day / 744 h) cryocooler runtime strictly as a **conservative demonstrated floor, not a replacement or swap-out schedule**, per Craig Hoenderop's 24 Dec 2026 voice direction ("Framing it as a floor, not a schedule"): the active cryocoolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus; the study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. Matches the parallel Booster Station active-cooling draft. No Rev 1.2 figure is deleted.

**Rev 1.2 (24 Dec 2026, AEDT): working baseline awaiting Craig Hoenderop's sign-off to lock.** Set the active cryocooler runtime window to **1 month (31 days / 744 hours), provisional** — matching the cryocooler supplier's 90 K engineering-model cryocooler's demonstrated 31-day ground thermal-vacuum run at the NASA SMiRF (CryoFILL, ICC 24, 16 June 2026) — until longer runtime is demonstrated, per Craig Hoenderop's 24 Dec 2026 voice direction ("we're just gonna make the runtime one month at the moment until it proves itself otherwise"). Kept the 6-month (180-day) figures alongside as the unproven extended-window sensitivity; added the fill-cadence caveat (15–17 tankers inside 31 days requires ~1 tanker every 1.8–2.1 days; once-a-week cadence takes 3.5–4 months) and noted N+2 redundancy (14 installed, 12 running, 2 spares) with on-orbit cooler replacement not yet designed in (UNKNOWN); no Rev 1.1 figure is deleted.

**Rev 1.1 (24 Dec 2026, AEDT): working baseline awaiting Craig Hoenderop's sign-off to lock.** Reworded the opening *What this paper is* section and Headline so readers see immediately that the design has moved from passive MLI alone to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable, with passive MLI kept as the reference baseline. Added **Scenario C (25-cycle reuse, $3.6M/hit hardware-only amortisation, refurb/ops excluded)** to the Headline passive boil-off cost table, the §1.2 launch-cost basis note, and §6.1 / §6.2 (scaled on reference medium-lift vehicle's 25-flight accounting life per SpaceX's 2026 IPO prospectus), per Craig Hoenderop's 24 Dec 2026 voice request. Published to `github.com/Craignut/starship-station` on Craig Hoenderop's voice go-ahead, 24 Dec 2026 (AEDT). No Rev 1.0 technical figure is changed or deleted; Rev 1.0 is kept unchanged locally.

**Rev 1.0 (22 Dec 2026, AEDT, local only, not published, not on GitHub, no PDF): working baseline awaiting Craig Hoenderop's sign-off to lock.** Adds in today's three Ship Station studies: Ship_Station_Housekeeping_And_Ascent_Check_Rev1.0.md, Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md and the Ship Station roll-out solar array deployment sequence study Rev 1.0. **Revision numbering:** the latest Ship Station paper draft before this one is Rev 0.9, and no Ship Station paper Rev 1.0 existed on disk, so this revision is Rev 1.0, the next number after Rev 0.9. A voice-call note on 22 Dec 2026 said "[adding] the honesty caveat into Rev 1.1 now." (verb changed to "adding" under the 26 Dec 2026 language rule) That number does not match the Ship Station paper sequence (the Booster Station paper is a separate document at Rev 1.1). No Ship Station paper revision is skipped: Rev 0.9 → Rev 1.0. **Changes:** title set to "Ship Station: Paper Draft, Rev 1.0" (labelling rule); headline gains a Rev 1.0 update block; new §2.4 (housekeeping power, roll-out solar array margin, battery, radiator, added mass and ascent payload check); new §3.5 (6-month functional demonstration scope and the blunt honesty caveat, with its gate table); new §3.6 (roll-out solar array physical deployment sequence and the mast mechanical catch); new §6.3 (6-month orbit-fuel savings and payback); new §8.5 (open items from today's studies); §11 gains Rev 1.0 conclusions. Why: Craig Hoenderop's calls on the voice line, 22 Dec 2026: the 6-month functional window ("we're not looking at life. We're just seeing, uh, if it'll actually work. Say for six months."), the roll-out solar array deployment question ("how the hell we're gonna put these solar panels out"), and "So put that into the next progression on the paper." after the honest answer that the 6-month cooler run is not demonstrated. No Rev 0.9 figure is changed or deleted; Rev 0.9 text is kept and new text is added beside it. Rev 0.8 and Rev 0.9 are kept unchanged.

**Rev 0.8 (22 Dec 2026, AEDT, local only, not on GitHub):** Added §6.1, "Ship Station: delivered orbital propellant price and arriving-ship refill cost". Before: §6 was headed "Cost" and marked as unwritten. After: §6 holds the delivered orbital propellant price per litre for 15, 16 and 17 tanker launches at US$90.0M/launch (PUBLISHED) and US$45.0M/launch (ASSUMED), and the total fuel value to refill one arriving Ship at 100%, 95%, 7/8 and 6/8 of a tank, framed around mission essentials, not affordability. Why: Craig Hoenderop's call, 22 Dec 2026, "Put them in now." No existing figure changed.
**Rev 0.7 (14 Dec 2026, 9:19 PM AEDT, local only, not on GitHub):** Fault 1 rewritten. Before: "1. **GitHub can't back up two core inputs yet (status rechecked 14 Dec 2026, 5:03 PM AEDT).** GitHub main of MLI-Boiloff-Study (merge commit a5031dd, PR #3, merged 1:22 PM AEDT 14 Dec 2026) holds file 01 Rev 1.1, file 04 Rev 1.2 and file 05 Rev 1.3, under the original file names. File 01 Rev 1.1 carries the 1,170 t LOX / 330 t LCH4 loads, but its litres and $/L are not recomputed and its LH2 56.1 t rows are still present. File 04 Rev 1.2 carries the 1,500 t Ship load, but its Ship rows are still on the Booster Station rate and it has no §5. The 1,530.0 t cross-check (file 01 Rev 1.2) and the 0.60 t/day derivation (file 04 Rev 1.7 §5) exist only locally. Corrected files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5 are prepared locally and are not on GitHub. Files 06 and 07 are not on GitHub." After: Fault 1 marked RESOLVED; files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5 are on main as of MLI-Boiloff-Study PR #4 (merge commit 1849fc7, 5:43 PM AEDT); both core inputs are on main; files 06 and 07 are still not on GitHub. Also added §8.3, "Ship Station: User Observation subnote 3, total recall is essential", as a peer to subnote 1. Why: Craig Hoenderop's call, 14 Dec 2026, 9:19 PM AEDT. No figures changed.

**Rev 0.6 (14 Dec 2026, 9:18 PM AEDT, local only, not on GitHub):** Added a user-observation subnote under Fault 4, "Ship Station: User Observation subnote 2 (Fault 4), subcooling managed by orbital timing", and cross-linked it with §8.2, which is renamed "Ship Station: User Observation subnote 1, self-caught faults". Before: Fault 4 had no subnote, and §8.2 had no cross-link. After: Fault 4 carries subnote 2, and the two subnotes link to each other as peer observations. Why: Craig Hoenderop's call, 14 Dec 2026, 9:18 PM AEDT. No figures changed.

**Rev 0.5 (14 Dec 2026, 6:53 PM AEDT, local only, not on GitHub):** Added §8.2, "Ship Station: User Observation subnote" (renamed subnote 1 in Rev 0.6). Before: §8 held §8.1 only. After: §8 holds §8.1 and §8.2. Why: Craig Hoenderop's call, 14 Dec 2026, 6:53 PM AEDT. No figures changed.

**Rev 0.4 (14 Dec 2026, AEDT):** Five known faults fixed on Craig Hoenderop's call ("fix all", 14 Dec 2026). (1) 1,530.0 t used as active figures. §2.2 total with propellant, before: "172.71 t + 1,530.0 t = 1,702.71 t (DERIVED; range 1,697.41–1,708.01 t)"; after: "172.71 t + 1,500 t = 1,672.71 t (DERIVED; range 1,667.41–1,678.01 t)". Headline total mass with propellant, before 1,702.71 t, after 1,672.71 t. §3.3, before "0.0392 %/day of 1,530.0 t", after "0.0400 %/day of 1,500 t". Headline boil-off cost, before: Scenario A $35,052/day; $12.79M/year and Scenario B $70,422/day; $25.70M/year (726.4 L/day split on the 1,530.0 t, priced at the rounded $/L of the 1,040,800 L LOX / 811,400 L fuel tank-volume basis); after: Scenario A $36,000/day; $13.14M/year and Scenario B $72,000/day; $26.28M/year (723.0 L/day split on the 1,170 t / 330 t baseline, priced at the exact $/L of the baseline load in litres; MLI-Boiloff-Study file 05 Rev 1.5, prepared locally, not on GitHub). The 1,530.0 t now appears only where it is labelled as the DERIVED cross-check (§1.2 and Fault 4) and in revision records. (2) Dome reason (§2.1 and §8.1 item 5), before: "(Craig Hoenderop's stated reason; public-source check pending)"; after: the public-source finding with URLs. It corrects the stated location: the header tanks are at the tip of the nosecone, LOX header on top and methane header directly below it, not in the forward dome. The decision (950 m², both domes wrapped) is unchanged. (3) Old GitHub notes (Fault 1 and §10.1), before: "GitHub main still has file 01 Rev 1.0 ... and file 04 Rev 1.1"; after: the GitHub main state checked 14 Dec 2026, 5:03 PM AEDT (file 01 Rev 1.1, file 04 Rev 1.2, file 05 Rev 1.3; files 06 and 07 not on GitHub). The §3.3 citation of "file 04 §5" now says that §5 is in the local revisions only. (4) §1.1, before: "52 m height (PUBLISHED, as cited in the Nov 2026 paper)"; after: "52.1 m height (PUBLISHED (secondary report), Block 2, Wikipedia)", with Ship 33 sourced as the first Block 2 Ship (PUBLISHED (secondary report), Spaceflight Now). (5) The MLI-Boiloff-Study leftovers are fixed in local files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5. None of them is on GitHub yet. Why: Craig Hoenderop's call; reported figures over derived. Not changed: the 172 t Block 3 dry mass (still FLAGGED), the line 65 citation, and the 950 m² current baseline. **Double-count fix (Rev 0.4, 14 Dec 2026, 5:09 PM AEDT):** headline boil-off cost, before (launch cost charged once against the LOX litres and again against the LCH4 litres, summed, so counted twice): Scenario A $36,000/day; $13.14M/year and Scenario B $72,000/day; $26.28M/year. After (launch cost charged once against the whole 1,500 t load, 1,807,407 L; blended $24.90/L and $49.80/L): Scenario A $18,000/day; $6.57M/year and Scenario B $36,000/day; $13.14M/year (723.0 L/day × blended $/L; cross-check launch cost × 0.0400 %/day). The $35,052 / $70,422 figures were double counted the same way. Why: launch cost counted twice; Craig Hoenderop's call 14 Dec 2026, 5:09 PM AEDT. **Block 3 references (Rev 0.4, 14 Dec 2026, 5:11 PM AEDT):** dry mass, before: 172 ± 5.3 t (IFT-12, Block 3 Ship, relayed by SpaceX news); after: 161 ± 3.6 t (PUBLISHED (secondary report), Block 2 Ship, average of the five Block 2 flights IFT-7 to IFT-11, community analysis on r/SpaceXLounge, https://www.reddit.com/r/SpaceXLounge/comments/1oe4c1v/block_2_starship_dry_mass_estimate_from_ift/). Dry mass with MLI, before 172.71 t (range 167.41–178.01 t), after 161.71 t (range 158.11–165.31 t). Total with propellant, before 1,672.71 t (range 1,667.41–1,678.01 t), after 1,661.71 t (range 1,658.11–1,665.31 t). This supersedes the earlier note in this revision line that the 172 t was left unchanged. Also updated: §8.1 item 1, Fault 5 and the Headline. Why: Block 3 references replaced, Craig Hoenderop 14 Dec 2026, 5:11 PM AEDT.

**Rev 0.3 (14 Dec 2026, AEDT):** Vehicle designation corrected to match the Block 2 load baseline, approved by Craig Hoenderop. Before: "Starship V3 Ship" (Preamble; §1.1), "a V3 Ship dry mass" and "the V3 Ship" (§2.2). After: "Starship Block 2 Ship (Ship 33 class)" (Preamble; §1.1), "a Block 2 Ship dry mass" and "the Block 2 Ship" (§2.2). Why: the paper is stated on a Block 2 basis (Craig Hoenderop, 14 Dec 2026); the V3 wording was carried over from the Nov 2026 paper and not updated. Not changed: the 172 ± 5.3 t dry mass (IFT-12, Block 3 Ship) stays as-is and is flagged, as no Block 2 dry-mass source exists. Known faults left in place: dome reason (§2.1, §8.1 item 5), figures still on 1,530.0 t, and the old GitHub notes (Fault 1, §10.1). **Audit fixes (14 Dec 2026, AEDT, Rev 0.3 kept):** §1.2 note on the Nov 2026 split, before "is replaced here by the volume-derived split above", after "is not used. The baseline split is the PUBLISHED (secondary report) 1,170 t LOX / 330 t LCH4 above; the volume-derived split in the table is a cross-check only." Fault 4, before "the 1,530.0 t assumes 1 atm boiling-point density", after "the 1,530.0 t volume-derived cross-check (not the 1,500 t baseline) assumes 1 atm boiling-point density". Why: both contradicted the PUBLISHED (secondary report) 1,500 t baseline (error audit, 14 Dec 2026). Wording only; no figures changed. **Audit fixes 2 (14 Dec 2026, AEDT, Rev 0.3 kept):** boil-off split (§3, line 124) before 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = 726.4 L/day on the old 1,530.0 t proportions, after 468.0 kg/day LOX (410.2 L) + 132.0 kg/day LCH4 (312.8 L) = 723.0 L/day on the PUBLISHED (secondary report) 1,170 t LOX / 330 t LCH4 baseline; headline table (line 41) 726.4 L/day → 723.0 L/day; line 65 citation of file 01 Rev 1.2 labelled local-only. Why: error audit, 14 Dec 2026; total stays 0.60 t/day. **Audit fix 3 (14 Dec 2026, AEDT, Rev 0.3 kept):** headline table (line 41) before 0.0392 %/day of 1,530.0 t, after 0.0400 %/day of 1,500 t (0.60 t/day ÷ 1,500 t, PUBLISHED (secondary report) baseline). Why: fault flagged after audit fixes 2; Craig Hoenderop asked for the fix.

**Rev 0.2 publication update (14 Dec 2026, AEDT):** Title set to "Ship Station Paper Draft, Rev 0.2" (approved by Craig Hoenderop). Ship Station load moved to the PUBLISHED (secondary report) Block 2 current baseline per Craig Hoenderop (reported figures over derived). Before: 1,530.0 t (1,187.6 t LOX + 342.4 t LCH4), DERIVED from tank volumes. After: 1,500 t (1,170 t LOX + 330 t LCH4), PUBLISHED (secondary report), Block 2 (Wikipedia and Coracle Research, quoting SpaceX's April 2024 announcement; SpaceX original was not found). Boil-off 0.60 t/day: before, current baseline, DERIVED; after, the same 0.60 t/day, DERIVED, accepted by Craig Hoenderop (14 Dec 2026). Why: Craig Hoenderop's calls, 14 Dec 2026. Figures computed on 1,530.0 t were not recomputed in this revision.

**Revision history:**
**Rev 1.0 (22 Dec 2026, AEDT, local only, not published, not on GitHub, no PDF):** the full Rev 1.0 revision note is printed once, above. Rev 1.3 printed it twice; the repeat is removed in Rev 1.4.

**Rev 0.9 (22 Dec 2026, AEDT, local only, not on GitHub):** Propellant-storage baseline flipped to **MLI + active cryocoolers (zero-loss orbit fuel)** as the primary working baseline, on Craig Hoenderop's go-ahead "Flip 'em." (22 Dec 2026), following his working-baseline direction of 22 Dec 2026, 11:31 AM AEDT. Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Before: headline and §3 carried passive MLI boil-off (0.60 t/day) as the current baseline, with no cryocooler plant. After: the headline names MLI + active cryocoolers as the primary working baseline; the passive figures stay as the reference case that the coolers cancel; new §2.3 adds the ZBO plant to the mass summary; new §3.4 adds the Ship Station ZBO cryocooler sizing and packaging; new §6.2 adds orbit-fuel payback; new §8.4 lists ZBO open items; new §11 records the working conclusions. Sources: Ship_Station_ZBO_Cryocooler_Sizing_Rev1.0.md and 07_Zero_Fuel_Evap_Closure_And_Packaging_Rev1.0.md. Rev 0.8 is kept unchanged.

- **Rev 0.8 (22 Dec 2026, AEDT, local only):** added §6.1 delivered orbital propellant price and arriving-ship refill cost (mission essentials, not affordability). No existing figure changed. Not published.
- **Rev 0.7 (14 Dec 2026, AEDT, local only):** Fault 1 marked RESOLVED (files 01, 04 and 05 on main via MLI-Boiloff-Study PR #4, merge commit 1849fc7); added §8.3 Ship Station: User Observation subnote 3, total recall is essential. No figures changed. Not published.
- **Rev 0.6 (14 Dec 2026, AEDT, local only):** added Ship Station: User Observation subnote 2 under Fault 4 (subcooling managed by orbital timing); §8.2 renamed subnote 1 and cross-linked. No figures changed. Not published.
- **Rev 0.5 (14 Dec 2026, AEDT, local only):** added §8.2 Ship Station: User Observation subnote (self-corrections to be tracked under Total Recall). No figures changed. Not published.
- **Rev 0.4 (14 Dec 2026, AEDT):** five known faults fixed ("fix all"). 1,530.0 t active figures moved to 1,500 t (total with propellant 1,702.71 t → 1,672.71 t; §3.3 0.0392 → 0.0400 %/day; headline costs $35,052 / $70,422 per day → $36,000 / $72,000 per day). Dome-reason public-source check done, with a correction to the header-tank location; decision unchanged. Old GitHub notes rewritten to the actual main state. Block 2 height 52 m → 52.1 m (PUBLISHED (secondary report)), Ship 33 sourced. MLI-Boiloff-Study files 01, 04 and 05 corrected locally. See the revision line at the top. Same day, double-count fix: headline costs $36,000 / $72,000 per day → $18,000 / $36,000 per day (launch cost charged once against the whole 1,500 t load). Why: launch cost counted twice; Craig Hoenderop's call 14 Dec 2026, 5:09 PM AEDT. Block 3 references: dry mass 172 ± 5.3 t (Block 3, IFT-12) → 161 ± 3.6 t (PUBLISHED (secondary report), Block 2, IFT-7 to IFT-11); dry mass with MLI 172.71 → 161.71 t; total with propellant 1,672.71 → 1,661.71 t. Why: Block 3 references replaced, Craig Hoenderop 14 Dec 2026, 5:11 PM AEDT.
- **Rev 0.3 (14 Dec 2026, AEDT):** vehicle designation "Starship V3 Ship" / "V3 Ship" → "Starship Block 2 Ship (Ship 33 class)" / "Block 2 Ship" in the Preamble, §1.1 and §2.2; Block 3 dry mass flagged, not changed. Audit fixes (wording only): §1.2 Nov 2026 split note and Fault 4 aligned with the 1,500 t baseline. Audit fixes 2: boil-off split and headline moved to 723.0 L/day on the 1,170 / 330 t baseline; line 65 citation labelled local-only. Audit fix 3: line 41 percentage moved to 0.0400 %/day of 1,500 t. See the revision line at the top.
- **Rev 0.2 publication update (14 Dec 2026, AEDT):** title set to "Ship Station Paper Draft, Rev 0.2" (approved by Craig Hoenderop); load 1,530.0 t (1,187.6 t LOX + 342.4 t LCH4, DERIVED) → 1,500 t (1,170 t LOX + 330 t LCH4, PUBLISHED (secondary report), Block 2); 0.60 t/day boil-off marked accepted by Craig Hoenderop. See the revision line at the top. First version published to GitHub.
- **Rev 0.2 (14 Dec 2026, AEDT):** reordered to the originally scoped outline and recorded the dome-wrap confirmation.
  - *Section reorder:* before, Rev 0.1 order "1 Title and introduction · 2 Design basis and assumptions · 3 Mass budget · 4 MLI process and boil-off · 5 Bare-ship baseline · 6 Tanker fill counts · 7 Propellant cost · 8 Propellant transfer (open) · 9 Uncertainties and falsification · 10 Methods and sources" → after, scoped order "1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Ship baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer (optional) · 8 Uncertainties · 9 Methods and labels · 10 Sources and revision history". Why: Craig Hoenderop asked for the originally scoped outline. The Rev 0.1 introduction material became an unnumbered preamble; all existing content kept; headings and cross-references renumbered.
  - *Dome-wrap confirmation:* before, 950 m² current baseline with a 724 m² / 0.54 t barrel-only alternative, and dome insulation not settled → after, 950 m² MLI area (barrel plus both domes) confirmed: both domes wrapped in MLI at 0.745 kg/m²; 0.54 t barrel-only option retired. Why: Craig Hoenderop's call, 14 Dec 2026, 11:43 AM AEDT (current baseline per Craig Hoenderop's call, not locked). The barrel-only dry-mass and total figures (172.54 t and 1,702.54 t) were removed with it.
  - *Fault 2* → RETIRED in Rev 0.2 (the back-calculated 950 m² sourcing note still stands). *Fault 6* → resolved in Rev 0.2. Faults list added before section 10.
- Rev 0.1 (14 Dec 2026): first draft. Sections 1 (title and introduction) and 2 (design basis and assumptions) only; sections 3–10 not written at that revision.

---

## Preamble (unnumbered)

### What this paper is
This paper examines a Starship Block 2 Ship (Ship 33 class) used as a low Earth orbit propellant depot, called the **Ship Station**. The work began with passive multilayer insulation (MLI) alone to establish what the depot holds, weighs, and loses to boil-off. Following the delivered orbit-fuel cost and daily boil-off findings, the working baseline has moved to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable. The passive MLI figures remain as the reference case the active cooling plant is sized to cancel. It is an independent engineering write-up from public sources and a stated model. It is not a SpaceX, NASA or FAA document, and SpaceX has not published an on-orbit boil-off rate for Starship.

**Rev 1.5 basis (26 Dec 2026).** This draft examines a **Starship Block 3 Ship (Starship V3)** used as a low Earth orbit propellant depot, the **Ship Station — Orbital Depot**, with a **split nose cone** that releases the twin roll-out solar-array blankets (Decision-Log Entries 013–015). Propellant load **1,600 t** (PUBLISHED, SpaceX Starship specifications page). The Rev 1.4 Block 2 wording in the paragraph above is kept as published history. The storage baseline is unchanged: MLI plus active cryocooling, targeting as close to zero boil-off as is practicable, with passive MLI kept as the reference case.

### What it is not
The Ship Station is not the Booster Station. The Booster Station (a stripped Super Heavy used as a depot) is a separate design with its own paper. **No Booster Station figure is used as a Ship Station figure anywhere in this paper.** The only thing taken from the Booster Station is the **MLI process**: the blanket specification and the method for turning a heat flux into a boil-off rate. That process is reused by reference, not re-derived. It lives in:
- the 1 Dec 2026 Booster paper, §4 "Thermal design and MLI" (Booster_Station_Option_A_Paper_1Dec2026.pdf), and
- Option A Booster Station Schematics Rev 1.1, sheets 1, 6 and 8 (Option_A_Booster_Station_Schematics_Rev1.1_6Dec2026.pdf),

both in [github.com/Craignut/starship-papers](https://github.com/Craignut/starship-papers), main branch (the 1 Dec 2026 archive, kept for old links; Rev 1.3 cited the same files under the repository's later name, github.com/Craignut/booster-station).

### Headline (Rev 0.9: primary working baseline MLI + active cryocoolers; passive MLI figures kept as reference)

**Primary working baseline (Rev 0.9, wording updated Rev 1.1): MLI plus active cryocooling, targeting as close to zero boil-off as is practicable.** Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Direction set by Craig Hoenderop, 22 Dec 2026, 11:31 AM AEDT; flip applied on his go-ahead "Flip 'em.", 22 Dec 2026. The passive MLI figures below are kept as the reference case the cryocoolers cancel.

| Primary working baseline item (Rev 0.9) | Value | Label |
|---|---|---|
| Storage baseline | MLI + active cryocoolers (as close to zero boil-off as practicable) | Working baseline, not locked |
| Heat leak cancelled | 1.95 kW (1,095.8 W LOX + 854.2 W LCH4, volume-share split) | DERIVED |
| Cryocooler input, cryocooler supplier N+2 central | 13.099 kWe (range 13.099–25.694 kWe across four published 90 K bases) | DERIVED |
| ZBO hardware mass | 2.857 t (station-heritage battery) / 2.697 t (modern battery) | DERIVED |
| Dry mass with MLI + ZBO | 164.567 t (161.71 t + 2.857 t) | DERIVED; dry-mass source weak |
| Mass and dollar payback | 4.76 days | DERIVED |
| Passive orbit-fuel loss avoided | $540,000–$612,000/day (US$90.0M/launch, 15–17 tankers) | DERIVED |
| 5-year propellant kept | 1,095.0 t, worth $985.5M–$1,116.9M | DERIVED |

| Item | Value | Label |
|---|---|---|
| Propellant load, incl. headers | 1,500 t (1,170 t LOX + 330 t LCH4) | PUBLISHED (secondary report) (Block 2) |
| MLI blanket mass | 0.71 t (950 m² × 0.745 kg/m²); range 0.59–0.83 t | DERIVED |
| Passive boil-off with MLI (reference case cancelled by the ZBO coolers, Rev 0.9) | 0.60 t/day = 723.0 L/day; 0.0400 %/day of 1,500 t | DERIVED, accepted by Craig Hoenderop 14 Dec 2026 (split into LOX and LCH4 ASSUMED) |
| Boil-off cost, Scenario A ($45M/hit) | $18,000/day; $6.57M/year (723.0 L/day × $24.90/L blended, launch cost charged once over 1,807,407 L) | DERIVED from ASSUMED launch amortisation |
| Boil-off cost, Scenario B ($90M/hit) | $36,000/day; $13.14M/year (723.0 L/day × $49.80/L blended, launch cost charged once over 1,807,407 L) | DERIVED from ASSUMED launch amortisation |
| Boil-off cost, Scenario C (25-cycle, $3.6M/hit hardware-only; refurb/ops excluded) | $1,440/day; $0.526M/year ($525,600/year) (723.0 L/day × $1.99/L blended, launch cost charged once over 1,807,407 L; scaled on reference medium-lift vehicle 25-flight accounting life) | DERIVED from ASSUMED 25-cycle hardware-only amortisation |
| Dry mass with MLI | 161.71 t (161 ± 3.6 t + 0.71 t) | PUBLISHED (secondary report) (weak source, Block 2) + DERIVED |
| Total mass with propellant | 1,661.71 t | DERIVED |

The mass and cost figures are carried through sections 2 and 3 onward; the dollar figures come from MLI-Boiloff-Study file 05 (see §10.1).

**Rev 1.0 update (22 Dec 2026, working baseline awaiting Craig Hoenderop's sign-off to lock):** the Rev 0.9 table above is kept unchanged. Today's studies add the figures below.

| Rev 1.0 item | Value | Label |
|---|---|---|
| Continuous load, ZBO + housekeeping | 13.099 kWe + 1.50 kWe = 14.599 kWe | DERIVED; housekeeping carried from Booster Station (ASSUMED there) |
| 2 roll-out solar-array wings (56.0 kW BOL), spare after ZBO + housekeeping | **21.094 kW BOL** (37.67 %), conservative 0.90 derate kept | DERIVED |
| Added mass on ascent, N+2 (14 coolers), incl. MLI 0.708 t, 2 roll-out solar arrays, housekeeping, mast mid 0.250 t | **4.209 t** = 12.02 % of 35 t Block 2 reference; 8.77 %–10.32 % of Flight 16's 40.8–48.0 t | DERIVED |
| Added mass on ascent, N+1 (13 coolers) | **4.124 t** (85 kg less than N+2) | DERIVED |
| 6-month (180-day) propellant saved | **108.0 t**, worth **US$97.20M–$110.16M** | DERIVED |
| Full added-mass payback, N+2 / N+1 | **7.01 days** (25.66× mass leverage) / **6.87 days** | DERIVED |
| 6-month run demonstrated on the flight-class 90 K high-capacity cooler | **UNKNOWN**: longest published run 31 days (744 h), ground, NASA | UNKNOWN |
| Rigid aft-hinged mast reaches the forward standoff | **NO**: 3.5 m short (6.0 m blanket width along the mast axis) | DERIVED |
| Deployment exit: jettisonable nose cap | **YES**: 2.87 m opening needed inside the 8.0 m bay, 5.13 m margin | DERIVED |

> **Cost bottom line (Rev 1.4; working baseline, not locked).**
> - **Passive MLI reference loss, Ship Station, 0.60 t/day:** $18,000/day (Scenario A, $45M/hit), $36,000/day (Scenario B, $90M/hit), $1,440/day (Scenario C, $3.6M/hit, 25-cycle hardware-only). DERIVED from ASSUMED launch amortisation, the station's own launch charged once over 1,500 t.
> - **Booster Station Rev 1.6 comparison, same basis, 0.89 t/day on 3,650 t:** $10,973/day (A), $21,945/day (B), $878/day (C). DERIVED. On this basis Ship Station's passive loss costs more per day than Booster Station's, because the Ship's smaller 1,500 t load carries a larger share of one launch per tonne.
> - **Delivered orbit-fuel basis (§6.1, 15 tankers at US$90.0M/launch, US$900,000/t):** Ship Station US$540,000/day. DERIVED. This is a different basis from the amortised figures above; the two are not interchangeable.
> - **Fill one 1,500 t depot, delivered price:** $1.350B–$1.530B at US$90.0M/launch across 15–17 tankers. DERIVED.
> - **MLI + active cryocoolers:** central ZBO mass 2.857 t repaid in 4.76 days; full added mass repaid in 7.01 days (N+2) or 6.87 days (N+1); 108.0 t kept over 180 days, worth US$97.20M–$110.16M. DERIVED. ZBO hardware purchase cost: UNKNOWN.

### Scope and exclusions
- LEO only. One Ship as the depot.
- **No cargo, payload, payload-satellite or PEZ dispenser mass is included in any figure.** None was found in any Ship source, and none is added. The PEZ dispenser is not stated as removed on this depot variant; only its mass is not separately booked.
- Nothing is carried over from the Booster Station design (its tiles deletion, engine count, power plant or transfer rules).

**Rev 1.5 scope note (published 28 Dec 2026).** Still LEO only, one Ship as the depot. Rev 1.5 carries over Booster Station's transfer baseline (§7.3). The eclipse / shadow-only (dark side of Earth) refueling rule is **LOCKED (Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT)**. The pressure-fed method and 0.25 m bore stay provisional [PROVISIONAL / ASSUMED], pending Craig Hoenderop's decision. No other Booster Station design figure (tiles deletion, engine count, power plant) is carried over. Booster Station figures appear in §6.4 only as a labelled comparison of the two depots, never as Ship Station figures.

### Contents
Preamble · 1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Ship baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer (optional) · 8 Uncertainties · 9 Methods and labels · Faults flagged in drafting · 10 Sources and revision history · Rev 1.5 additions: §5.1, §6.4, §7.2–§7.4, §8.6 · §3.7.11 (28 Dec 2026 porthole and gate-swing baseline) · 11 Ship Station: working conclusions (Rev 0.9, with Rev 1.0 additions) · Figures (Orbital Depot Rev 1.4, deterministic Blender `bpy`)

---

## 1. The vehicle

### 1.1 Vehicle
**Rev 1.5 vehicle note (26 Dec 2026).** Rev 1.5 basis: Starship Block 3 Ship (Starship V3), 9 m diameter (PUBLISHED, SpaceX specifications), propellant 1,600 t (PUBLISHED, SpaceX Starship specifications page). The v2 Block 3 render scene uses 52.1 m length as model scale only; a Block 3 height source is not re-checked in this draft (UNKNOWN for this draft). Block 3 dry mass: UNKNOWN (§8.6 item 1). The Block 2 paragraph above is kept as published Rev 1.4 history.

Starship Block 2 Ship (Ship 33 class; Ship 33 was the first Block 2 Ship, flown on Flight 7, PUBLISHED (secondary report), Spaceflight Now, 4 Jan 2025, https://spaceflightnow.com/2025/01/04/spacex-to-attempt-first-payload-deployment-engine-reuse-during-starship-flight-7/), 9 m diameter (PUBLISHED, SpaceX specifications) and 52.1 m height (PUBLISHED (secondary report), Block 2, Wikipedia "Starship (spacecraft)", https://en.wikipedia.org/wiki/Starship_(spacecraft)). The Nov 2026 paper cited 52 m. SpaceX's Starship page (https://www.spacex.com/vehicles/starship/) gives 52 m / 171 ft but names no block, and it lists a 1,600 t propellant capacity, which does not match the Block 2 load, so it is not used as the Block 2 height source. Orbit for all thermal work: 400 km circular LEO (ASSUMED, the Nov 2026 paper's modelled aggregation altitude).

### 1.2 Propellant load
**Rev 1.5 baseline load (26 Dec 2026): 1,600 t (1,248 t LOX + 352 t LCH4), Block 3 / V3.**

| Tank | Mass | Share | Label |
|---|---|---|---|
| LOX | **1,248 t** | 78.0 % | DERIVED: 1,600 t × 1,170 / 1,500 |
| LCH4 | **352 t** | 22.0 % | DERIVED: 1,600 t × 330 / 1,500 |
| **Total** | **1,600 t** | 100 % | PUBLISHED (SpaceX Starship specifications page, 1,600 t propellant capacity; labelled Block 3 on Wikipedia, as recorded in Rev 1.4) |

- Ratio check (DERIVED): Rev 1.4 ratio 1,170 / 330 = **3.54545... : 1**. Rev 1.5 ratio 1,248 / 352 = **3.54545... : 1**. Same ratio.
- The split of 1,600 t is not published by SpaceX. It is DERIVED by keeping the Rev 1.4 Block 2 mass ratio. It assumes the tank load follows that ratio, not the engine mixture ratio.
- Litres at 1 atm normal-boiling-point density (DERIVED; loading density ASSUMED as in Rev 1.4): LOX 1,248 t ÷ 1,141 kg/m³ = **1,093,777 L**; LCH4 352 t ÷ 422 kg/m³ = **834,123 L**; total **1,927,901 L** (1,927,900.6 L).
- The Rev 1.4 Block 2 load (1,500 t: 1,170 t LOX + 330 t LCH4) and the 1,530.0 t volume-derived cross-check below are kept as history / cross-check. The Block 3 tank volumes are not separately sourced, so the volume cross-check is not recomputed for Block 3: UNKNOWN.
- The split nose cone does not change the propellant load. Header-tank arrangement on Block 3: not re-checked in this draft.

**Current baseline load: 1,500 t (1,170 t LOX + 330 t LCH4), PUBLISHED (secondary report), Block 2** (Wikipedia and Coracle Research, quoting SpaceX's April 2024 announcement; SpaceX original was not found). Reported figures over derived. The 1,600 t figure is labelled Block 3 on Wikipedia and is not used. The volume-derived load below (MLI-Boiloff-Study file 01 Rev 1.2, local-only, not on GitHub) is kept as a DERIVED cross-check only:

| Tank | Volume | Density at 1 atm NBP | Mass | Label |
|---|---|---|---|---|
| LOX | 1,023 m³ main + 17.8 m³ header = 1,040.8 m³ | 1,141 kg/m³ (PUBLISHED, NIST) | 1,187.55 t, shown as 1,187.6 t | DERIVED |
| LCH4 | 792 m³ main + 19.4 m³ header = 811.4 m³ | 422 kg/m³ (PUBLISHED, NIST) | 342.41 t, shown as 342.4 t | DERIVED |
| **Total** | 1,852.2 m³ | | **1,530.0 t** (1,529.96 t) | DERIVED |

- The tank volumes are labelled PUBLISHED / DERIVED in file 01; that file does not cite a primary source for them. See open item 7 (§8.1).
- Loading at 1 atm normal-boiling-point density is ASSUMED. Subcooled loading would carry more mass in the same volume.
- The 1,248 t LOX / 352 t LCH4 split of the 1,600 t is DERIVED in the Nov 2026 paper and is not used. The baseline split is the PUBLISHED (secondary report) 1,170 t LOX / 330 t LCH4 above; the volume-derived split in the table is a cross-check only.

### 1.3 Operations inputs used later
- Tanker delivery 100 t per flight: ASSUMED.
- Tanker cadence 6 days: PUBLISHED (secondary report), SpaceX's target as described by NASA OIG IG-26-004 (10 Mar 2026); not a SpaceX statement and not demonstrated. A 2-day cadence is an ASSUMED aggressive case.
- Launch-cost basis for dollar figures: US$90.0M per dedicated Starship launch (PUBLISHED, a commercial space-station operator's FY2025 SEC 10-K, 10 Mar 2026); Scenario A $45M/hit (two-cycle reuse), Scenario B $90M/hit (single cycle), and Scenario C $3.6M/hit (25-cycle hardware-only amortisation scaled on reference medium-lift vehicle's 25-flight accounting life, excluding refurbishment and launch operations) are ASSUMED amortisations.

---

## 2. Mass

### 2.1 MLI baseline (current baseline per Craig Hoenderop's call)
**Areal mass:** 0.745 kg/m², the mid of the Booster spec's 0.62–0.87 kg/m² range for the blanket with a bumper-strip allowance (mid DERIVED; the bumper-strip grid is ASSUMED in the Booster paper). That the Ship carries the same bumper allowance is ASSUMED.

**Area, and how it links mass to heat.** The 1 W/m² + 1 kW basis sets the *heat load*, not the mass. The area ties the two together:

| Case | Area | Source of area | MLI mass at 0.745 kg/m² | Range at 0.62–0.87 kg/m² | Label |
|---|---|---|---|---|---|
| **Current baseline** | **950 m²** | (1.95 kW − 1 kW) ÷ 1 W/m², the area implied by the 0.60 t/day derivation; equals Coracle Research's 950 m² barrel plus two domes (PUBLISHED (secondary report), independent analysis, quoted in the Nov 2026 paper) | **0.71 t** (0.708 t) | 0.59–0.83 t (0.589–0.827 t) | DERIVED |

**950 m² MLI area (barrel plus both domes) confirmed: both domes wrapped in MLI at 0.745 kg/m²; barrel-only option retired** (see retired line below). Current baseline per Craig Hoenderop's call (Craig Hoenderop, 14 Dec 2026, 11:43 AM AEDT). Craig Hoenderop's stated reason: the forward dome's header tank holds methane for the landing burn, so it must be insulated. **Public-source check (Rev 0.4), a correction to the stated location:** the header tanks are not in the forward dome of the main tanks. They are mounted at the tip of the payload bay. The LOX header tank forms the top of the nosecone, and the methane header tank is attached directly below it (PUBLISHED (secondary report), Wikipedia "Starship (spacecraft)", Payload bay section, https://en.wikipedia.org/wiki/Starship_(spacecraft); no block is named). So the forward header position holds a LOX header and a methane header, not methane only. An older statement by Elon Musk (Feb 2020, prototype era) put the O2 header at the nosecone tip and the CH4 header inside the main CH4 tank (PUBLISHED (secondary report), https://elonmuskarchive.org/posts/1230368684226547713). The two sources differ on where the methane header sits. No SpaceX primary source was found that settles it for Block 2. Header tanks being used for landing: SN8 failed its landing "due to low methane header tank pressure" (PUBLISHED (secondary report), same Wikipedia page). Whether the nosecone header tanks fall inside the 950 m² wrapped area has not been established (see item 4, §8.1). The decision stands as the current baseline. The 950 m² case is the only MLI case. Not locked.

- **RETIRED (Rev 0.2, 14 Dec 2026):** the Rev 0.1 barrel-only alternative existed as "Alternative; 724 m² (barrel only); π × 9 m × (14.7 m LOX + 10.9 m LCH4); lengths from Coracle Research (PUBLISHED (secondary report)), area DERIVED in the Nov 2026 paper; 0.54 t (0.539 t); 0.45–0.63 t; DERIVED". Retired 14 Dec 2026, 11:43 AM AEDT, by Craig Hoenderop's call that both domes are wrapped in MLI. No boil-off rate had been derived for the barrel-only case.

The Nov 2026 paper does not state 950 m² as an insulated area; it is back-calculated here from its 1.95 kW (DERIVED).

### 2.2 Dry mass (current baseline, weak source)
- **161 ± 3.6 t: PUBLISHED (secondary report), Block 2.** Average dry mass of the Block 2 Ship over the five Block 2 test flights, IFT-7 to IFT-11, from a community analysis of the flight data posted on r/SpaceXLounge, "Block 2 Starship dry mass estimate from IFT flight data" (https://www.reddit.com/r/SpaceXLounge/comments/1oe4c1v/block_2_starship_dry_mass_estimate_from_ift/), read directly on 14 Dec 2026. The same author's earlier analysis over IFT-7 to IFT-10 gave 164 ± 1.4 t (https://www.reddit.com/r/SpaceXLounge/comments/1nfcf8u/block_1_and_block_2_starship_performance_results/). **This is a weak source:** it is a community analysis, not a SpaceX figure. The method, the basis of the ± 3.6 t, and whether any payload or payload simulators are excluded are not stated.
  - **REPLACED (Rev 0.4):** the 172 ± 5.3 t figure (IFT-12, Block 3 Ship, PUBLISHED (secondary report), SpaceX news relayed 30 Jun 2026, https://nerranetwork.com/blog/spacex/ep018.html) is no longer used, because it is a Block 3 figure.
- SpaceX has not published a Block 2 Ship dry mass. Public estimates span **85 t to 220 t** (PUBLISHED (secondary report)): 85 t (Wikipedia, Block 2, "better source needed"), 100 t (Elon Musk, 2021, Block 1), 120, 160 and 200 t (a third-party research note, github.com/mbackschat/starship-physics-lab, last updated 30 Sep 2026), and 220 t (the same note, reconstructed from Flight 13's relight).
- No public itemised split (structure, tanks, TPS, engines, flaps, avionics) was found for the Block 2 Ship, so none is shown.
- **Dry mass with MLI: 161 t + 0.71 t = 161.71 t** (DERIVED; range 158.11–165.31 t using the reported ± 3.6 t). That the reported 161 t contains no MLI blanket is ASSUMED.
- **Total with propellant: 161.71 t + 1,500 t = 1,661.71 t** (DERIVED; range 1,658.11–1,665.31 t).
- Excluded from the ledger: cargo, payload and PEZ dispenser mass. The PEZ dispenser is not stated as removed; only its mass is not separately booked. See Preamble, Scope and exclusions.

### 2.3 Ship Station: dry mass with MLI + active cryocoolers (Rev 0.9, working baseline, not locked)

| Item | Value | Label |
|---|---|---|
| Dry mass with MLI (§2.2) | 161.71 t | PUBLISHED (secondary report) (weak source) + DERIVED |
| ZBO hardware, cryocooler supplier N+2, station-heritage battery | +2.857 t | DERIVED |
| ZBO hardware, cryocooler supplier N+2, modern battery | +2.697 t | DERIVED |
| **Dry mass with MLI + ZBO, station-heritage battery** | **164.567 t** | DERIVED |
| Dry mass with MLI + ZBO, modern battery | 164.407 t | DERIVED |
| Total with propellant (1,500 t), station-heritage battery | 1,664.567 t | DERIVED |

ZBO hardware is added on top of the MLI; the MLI stays (zero-boil-off works only on top of the insulation). Range across cooler bases: 2.838–4.815 t (station-heritage battery). Ship Station ascent / orbit insertion with the ZBO mass aboard has not been computed: UNKNOWN, a stack-level item (no Ship Station ascent computation exists).

### 2.4 Ship Station: housekeeping power, roll-out solar array margin and ascent mass (Rev 1.0, working baseline, not locked)

Source: Ship_Station_Housekeeping_And_Ascent_Check_Rev1.0.md (local only). Central basis: cryocooler supplier N+2, station-heritage battery, housekeeping 1.5 kWe, mast mid 0.25 t. Labels: cooler basis DERIVED; housekeeping 1.5 kWe ASSUMED (carried from Booster Station); mast mid ASSUMED (engineering estimate).

**Housekeeping.** 1.50 kWe is carried from the Booster Station Option A dark load (valves, controls, heaters; ASSUMED there). Ship Station has its own Ship-specific housekeeping source: **NO**. A Ship-specific figure is **UNKNOWN**.

**Solar margin.** BOL factor 2.39103 (DERIVED).

Label: required and spare BOL figures DERIVED; housekeeping cases ASSUMED; verdicts YES / NO.

| Case | ZBO (kWe) | HK (kWe) | Combined BOL required (kW) | Wings | Spare BOL (kW) | Verdict |
|---|---|---|---|---|---|---|
| cryocooler supplier N+2 central, HK 1.5 | 13.099 | 1.5 | **34.906** | 2 = 56.0 kW | **21.094** (37.67 %) | **YES** |
| cryocooler supplier N+2 central, HK 1.8 (1.5 + 0.3 standby) | 13.099 | 1.8 | 35.623 | 2 = 56.0 kW | 20.377 | **YES** |
| cryocooler supplier N+2 central, HK 4.0 (retired Booster figure) | 13.099 | 4.0 | 40.884 | 2 = 56.0 kW | 15.116 | **YES** |
| NASA CFMPP threshold, HK 1.5 | 25.694 | 1.5 | 65.021 | 3 = 84.0 kW | 18.979 | **YES** |
| NASA CFMPP threshold, HK 1.5 | 25.694 | 1.5 | 65.021 | 2 = 56.0 kW | −9.021 | **NO** |

**Eclipse battery, ZBO + housekeeping:** 33.133 kWh → **36.928 kWh** combined (housekeeping share 3.794 kWh); station-heritage battery mass 0.436 t → **0.486 t** (+0.050 t). DERIVED.

**Radiator band with housekeeping heat (1.5 kW):** 94.640 m² → **104.074 m²** (0.721 t → 0.773 t, +0.052 t). Axial length **3.681 m** full 360° wrap (booked 3.347 m) or **7.362 m** leeward 180° wrap (booked 6.694 m), both inside the cylindrical barrel of the 52.1 m overall Ship (exact clear barrel length minus nosecone and aft skirt UNKNOWN): **YES**. Areas, masses and lengths DERIVED. Full wrap applies if TPS is stripped; leeward half wrap applies if TPS tiles stay.

**Swing-out mast + SADA + harness:** mid 0.25 t used (band 0.15–0.35 t), ASSUMED (engineering estimate). Vendor mass: **UNKNOWN**.

**Mass build-up, cryocooler supplier N+2 central, station-heritage battery, HK 1.5 kWe:**

| Item | Mass (t) | Label |
|---|---|---|
| Ship dry mass with MLI | 161.71 | PUBLISHED (secondary report) (weak) + DERIVED |
| ZBO hardware with model array, station-heritage battery | 2.857 | DERIVED |
| Replace model array 0.370 t with 2 roll-out solar-array wings 0.662 t | +0.292 | DERIVED |
| ZBO hardware with 2 roll-out solar arrays, station-heritage battery | 3.149 | DERIVED |
| Housekeeping battery delta, station-heritage | +0.050 | DERIVED |
| Radiator band growth for housekeeping heat | +0.052 | DERIVED |
| Mast + SADA + harness, mid | +0.25 | ASSUMED (engineering estimate) |
| Added ZBO + wings + housekeeping + mast | 3.501 (3.401–3.601) | DERIVED |
| **Added incl. MLI 0.708 t, N+2** | **4.209** (4.109–4.309) | DERIVED |
| **Added incl. MLI, N+1 (13 coolers)** | **4.124** (85 kg less) | DERIVED |
| **Ship Station ascent dry mass, station-heritage battery** | **165.211** (165.111–165.311) | DERIVED; dry-mass source weak |
| Same, modern battery | 165.033 (164.933–165.133) | DERIVED |
| secondary source ~600 kg/wing sensitivity, added incl. MLI | 4.747 (dry 165.749 t) | DERIVED |

Change from the Rev 0.9 dry mass with MLI + ZBO (model array) 164.567 t to 165.211 t: +0.644 t (DERIVED).

**Ascent payload check.** Ship Station is the Ship itself, so the comparison is the added mass against payload capability.

Label: every figure in this table DERIVED.

| Case | Added incl. MLI (t) | % of 35 t Block 2 reference | % of 40.8 t | % of 48.0 t | Spare vs 40.8 t | Spare vs 48.0 t |
|---|---|---|---|---|---|---|
| N+2 | 4.209 | 12.02 % | 10.32 % | 8.77 % | 36.59 t | 43.79 t |
| N+1 | 4.124 | 11.78 % | 10.11 % | 8.59 % | 36.68 t | 43.88 t |

- Block 2 payload to orbit **35 t**: PUBLISHED (secondary report), Wikipedia "SpaceX Starship" table, with no reusable or expendable statement (reusable or expendable: **UNKNOWN**). 4.209 t = 12.02 % of 35 t; margin 30.791 t.
- Starship Flight 16 launched 21 Dec 2026, 21:13 UTC (22 Dec 2026, 08:13 AEDT) and deployed **24 V3 payload satellites** (PUBLISHED (secondary report)). V3 mass "~2,000 kg class", citing SpaceX's EU prospectus of 5 Jun 2026: 24 × 2,000 kg = **48.0 t**. SpaceX has not published an exact V3 launch mass. The **1.7 t** lower bound (24 × 1.7 t = **40.8 t**) has no source found: lower-bound source **UNKNOWN**.
- The 40.8–48.0 t is satellite mass only (DERIVED: 24 × 1.7 t and 24 × ~2.0 t); dispenser mass is not included, so the demonstrated lift is at least this.
- **YES** by payload margin. **UNKNOWN** by trajectory: orbit-insertion closure is a stack-level item; no Ship Station single-launch ascent / orbit-insertion computation exists. **UNKNOWN**: whether TPS tiles, flaps and engines stay; no verified Block 2 mass for them, so no removal saving is computed.

---

## 3. The MLI process

### 3.1 MLI process (reused from the Booster Station by reference)
**Process: reused from the Booster Station by reference.** Same 30-layer (25 mm) blanket specification (PUBLISHED, Booster Station MLI specification, by reference) and the same heat-flux method: a residual flux per square metre of insulated area plus a fixed attachment leak. Layup, layer densities, areal masses and method are in the Booster paper §4 and Schematics Rev 1.1 sheets 1, 6 and 8 (see Preamble, What it is not). They are not repeated or re-derived here.

### 3.2 Heat-leak basis (same method as the Booster Station)
- Residual MLI flux 1 W/m²: ASSUMED, a conservative installed value (Nov 2026 paper). Ground-test references: about 0.67 W/m² (SHIIVER coupons, 260 K warm boundary, PUBLISHED) and 0.22 W/m² (MHTB, 305 K warm boundary, PUBLISHED). None is a flight measurement, and there is no 9 m-class MLI flight data.
- Attachments and plumbing 1 kW: ASSUMED (Nov 2026 paper; stated range 0.3 to 3 kW).
- Total heat leak 950 m² × 1 W/m² + 1,000 W = **1.95 kW**: DERIVED from ASSUMED. This 1.95 kW is the Ship's own total, on the Ship's own area.

### 3.3 Boil-off (passive MLI reference case; superseded as primary baseline by §3.4 in Rev 0.9)
- **0.60 t/day**, 0.0400 %/day of 1,500 t: DERIVED, accepted by Craig Hoenderop (14 Dec 2026; passive reference case from Rev 0.9, not locked) (Nov 2026 paper best passive case; MLI-Boiloff-Study file 04 §5, in local Rev 1.7 and prepared Rev 1.8 only; GitHub main file 04 Rev 1.2 has no §5). Check: 1.95 kW × 86,400 s ÷ 600 kg = 280.8 kJ/kg effective latent heat (DERIVED), against about 278 kJ/kg for a LOX/LCH4 blend at mixture ratio 3.6 (file 04 §5, DERIVED).
- **Split by load mass (ASSUMED):** 468.0 kg/day LOX (410.2 L at 1,141 kg/m³) + 132.0 kg/day LCH4 (312.8 L at 422 kg/m³) = 600.0 kg/day = **723.0 L/day** (DERIVED from ASSUMED), split on the PUBLISHED (secondary report) 1,170 t LOX / 330 t LCH4 baseline. A split by tank volume or by latent heat would give different numbers; none has been computed.

### 3.4 Ship Station: MLI + active cryocoolers, ZBO sizing and packaging (Rev 0.9)

**Status:** primary working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Passive MLI (§3.3) is kept as the reference case.

**Heat leak and split.** 950 m² × 1 W/m² + 1 kW = 1.95 kW (DERIVED from ASSUMED (engineering estimate)). Split by tank volume as in the Booster Station method: LOX 1,095.8 W, LCH4 854.2 W (DERIVED). Leak-and-latent-heat conversion gives 0.589 t/day, 1.8 % below the booked 0.60 t/day; coolers are sized on the 1.95 kW heat, payback on 0.60 t/day.

| Cooler basis (N+2) | Cryocooler input (kWe) | Array BOL (kW) | Array (m² / t) | Battery (kWh) | Battery station-heritage / modern (t) | Radiator band (m² / t) | ZBO total, station-heritage (t) | ZBO total, modern (t) | Payback (days) |
|---|---|---|---|---|---|---|---|---|---|
| **cryocooler supplier flight projection (7.647 W/W @90 K)** | **13.099** | 31.32 | 90.2 / 0.370 | 33.1 | 0.436 / 0.276 | 94.6 / 0.721 | **2.857** | 2.697 | **4.76** |
| NASA CFMPP 90 K goal (8 W/W) | 13.703 | 32.77 | 94.4 / 0.387 | 34.7 | 0.456 / 0.289 | 98.6 / 0.743 | 2.916 | 2.749 | 4.86 |
| NASA Phase I (10.3 W/W) | 17.643 | 42.19 | 121.6 / 0.499 | 44.6 | 0.587 / 0.372 | 124.7 / 0.887 | 2.838 | 2.622 | 4.73 |
| NASA CFMPP 90 K threshold (15 W/W) | 25.694 | 61.43 | 177.0 / 0.726 | 65.0 | 0.855 / 0.542 | 179.7 / 1.190 | 4.815 | 4.501 | 8.02 |

Cooler-basis table: every figure DERIVED. Cooler units: 12 required + 2 spare = 14 installed (170 W class), 1.190 t. Broad-area-cooling tube network 0.139 t, scaled from the Booster Station 0.30 t by MLI area (ASSUMED (engineering estimate)); unscaled 0.30 t gives 3.018 t and 5.03 days.

**Redundancy sensitivity (cryocooler supplier):** N 2.687 t / 4.48 days; N+1 2.772 t / 4.62 days; N+2 2.857 t / 4.76 days. DERIVED.

**Packaging (07_Zero_Fuel_Evap_Closure_And_Packaging_Rev1.0.md), cryocooler supplier central:**

| Item | Value | Fit | Label |
|---|---|---|---|
| Radiator band 94.640 m², full 360° wrap | 3.347 m axial | YES, within cylindrical barrel (52.1 m overall Ship; exact clear barrel length UNKNOWN) | DERIVED |
| Radiator band, leeward-only 180° wrap | 6.694 m axial | YES, within cylindrical barrel (52.1 m overall Ship; exact clear barrel length and whether TPS tiles stay are UNKNOWN) | DERIVED |
| Deployable wings | 2 × 45.122 m² | YES by area; wing dimensions, stowed envelope and reentry survival UNKNOWN | DERIVED |
| Hull-wrapped array, sun side-on | 10.027 m axial; with band 13.374 m (360°) or 16.722 m (180°) | YES by length; delivered power UNKNOWN (needs ~π × cell area; end-on sun gives at most the 63.62 m² disk) | DERIVED |

### 3.5 Ship Station: 1-month (31-day) conservative demonstrated floor & 6-month sensitivity (Rev 1.3, working baseline, not locked)

**Conservative demonstrated floor — not a replacement schedule (Craig Hoenderop, voice, 24 Dec 2026).** Pending longer demonstrated runtime on the flight-class 90 K cryocooler from the cryocooler supplier, **1 month (31 days / 744 hours)** is carried as a **conservative demonstrated floor**, matching the longest published ground thermal-vacuum run of the cryocooler supplier's 90 K high-capacity engineering model (NASA SMiRF CryoFILL, Johnson et al., ICC 24, 16 June 2026: 31 days across steady-state and transient operations; 128 W EM at 90 K vs 170 W flight projection). **This is a floor, not a schedule:** the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years — anything beyond 31 days is a bonus. The study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. The 6-month (180-day) window is kept alongside as an unproven extended-window sensitivity.

**1-month (31-day / 744 h) provisional window summary (DERIVED, cryocooler supplier N+2 central):**
- **Single-unit 90 K ground run-time gate (31 days / 744 h):** **YES (ground TVAC, EM)**; flight-unit zero-g run-time remains **UNKNOWN**.
- **LEO eclipse cycles (400 km, 15.582 orbits/day):** **483.0 cycles** (4.60 % of the ~10,500 space station Li-ion cycles). DERIVED.
- **Passive boil-off avoided (0.60 t/day × 31 days):** **18.60 t** (22,413 L). DERIVED.
- **Mass leverage over 31 days:** **6.51×** ZBO-only (2.857 t, repaid in 4.76 days); **4.42×** full added mass N+2 (4.209 t, repaid in 7.01 days); **4.51×** full added mass N+1 (4.124 t, repaid in 6.87 days). DERIVED.
- **Orbit-fuel value saved in 31 days:** **US$16.74M–US$18.97M** at US$90.0M/launch (15–17 tankers); **US$0.670M–US$0.759M** at Scenario C US$3.6M/launch (25-cycle hardware-only). DERIVED.
- **CryoFILL SMiRF integration catches carried forward:** (1) 10 L neon buffer tank and compressor bypass valves required to avoid low-pressure chilldown alarms on a large cold tank; (2) flow-meter pressure drop (~2.5 psi) nearly eliminated cooling until removed; (3) tank thermal response lags cryocooler power changes by 8–10 hours.

**Extended 6-month (180-day) sensitivity (retained from Rev 1.0, unproven for 90 K flight-class unit):**

Source: Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md (local only).

**Scope (Craig Hoenderop, voice, 22 Dec 2026).** The question is whether the Ship Station MLI + active zero-boil-off cryocooler plant runs and holds zero boil-off over a **6-month functional window (180 days / 4,320 hours)**. The 5-year reliability / wear-out requirement is dropped for this check: first see whether it actually works for six months. Basis: cryocooler supplier flight projection (7.647 W/W at 90 K), station-heritage Li-ion battery, 2 roll-out solar-array wings, housekeeping 1.5 kWe, mast mid 0.25 t.

**Orbit and window.** 400 km LEO, period 92.414 min, worst eclipse 36.045 min, 15.582 orbits per day (DERIVED).

**6-month gate table (blunt, no soft yes):**

Label: key figures DERIVED unless the cell names a source; verdicts YES / NO / UNKNOWN.

| # | Gate (6-month window) | Verdict | Key figure |
|---|---|---|---|
| 1 | Thermal load and cooling capacity: 1.95 kW leak (1,095.8 W LOX ~90 K + 854.2 W LCH4 ~111.7 K) cancelled by 12 × 170 W units | **YES** | 12 × 170 W = 2,040 W ≥ 1,950 W |
| 2 | Electrical power: 2 roll-out solar-array wings (56.0 kW BOL) cover 13.099 kWe ZBO + 1.50 kWe housekeeping = 14.599 kWe | **YES** | Required 34.906 kW BOL; spare **21.094 kW BOL** (37.67 %) with the booked 5-year EOL derate 0.90 kept |
| 3 | Eclipse battery, 36.928 kWh, ~2,805 LEO cycles at 25 % DoD in 180 days | **YES** | 2,804.8 cycles = 26.7 % of the ~10,500 LEO cycles station-heritage Li-ion batteries were "performing well after" (PUBLISHED, NASA 2018) |
| 4 | Radiator band fit on the Ship cylindrical barrel (52.1 m overall height) | **YES** | 104.074 m² → 3.681 m full wrap / 7.362 m leeward half wrap (exact clear barrel length UNKNOWN) |
| 5 | Redundancy: full ZBO held with 1 unit failed | **YES** for N+1 (13 units) and N+2 (14 units); **NO** for N (12 units) | After 1 failure: N+1 has 12 units = 2,040 W; N has 11 units = 1,870 W < 1,950 W. N+2 holds full ZBO with 2 units failed |
| 6a | cryocooler supplier turbo-Brayton flight run-time heritage ≥ 4,320 h | **YES** | NICMOS: "operated almost continuously for another 6.5 years" (cryocooler supplier) ≈ 56,979 h; instrument scale, detectors ~75 K |
| 6b | Single high-capacity 90 K flight-class unit run-time heritage ≥ 4,320 h | **NO** published run ≥ 4,320 h found | Longest published: **31 days = 744 h**, ground (NASA CryoFILL, ICC 24, 16 Jun 2026) |
| 6c | 6-month continuous run demonstrated on the flight-class 90 K high-capacity unit | **UNKNOWN** | No published 4,320 h run of this unit found |
| 7 | Added-mass margin against demonstrated LEO lift | **YES** | 4.209 t (N+2) = 12.02 % of 35 t; 8.77 %–10.32 % of Flight 16's 40.8–48.0 t |
| 8 | Ship Station single-launch trajectory / orbit-insertion closure | **UNKNOWN** | Stack-level item; no Ship Station ascent computation exists |
| 9 | Hull configuration (TPS tiles, flaps, engines stay or strip) | **UNKNOWN** | No decision and no verified Block 2 mass split on disk |
| 10 | Multi-unit (12–14 cooler) parallel BAC manifold and zero-g tank integration at 1.95 kW | **UNKNOWN** | Not flight-demonstrated at this scale; an integration / demonstration item, not a life item |
| 11 | Nose-bay mast and wing deployment mechanism | See §3.6 | §3.6 finds the rigid aft-hinged mast **NO**; forward-hinged flip or telescoping mast **YES** by geometry; mechanism choice and dynamics **UNKNOWN** |

**Blunt honesty caveat.** On physics, thermal capacity, solar power, battery cycles, radiator fit, redundancy (N+1 and N+2) and payload margin the answer closes: **YES**. The answer is **not** a flat YES overall. A demonstrated 6-month run of the flight-class 90 K high-capacity cryocooler supplier unit is **UNKNOWN**: cryocooler supplier's smaller turbo-Brayton ran ~6.5 years (~56,979 h) on Hubble NICMOS, but that was an instrument-scale cooler at ~75 K; the longest published run of the flight-class 90 K high-capacity unit is **31 days (744 h)**, on the ground at the NASA (CryoFILL, June 2026). Dropping the 5-year wear-out requirement removes the 5-year reliability blocker. It does not by itself demonstrate a 6-month run of the flight-class 90 K unit. Still **UNKNOWN** inside the 6-month window: multi-cooler BAC manifold integration in zero-g, single-launch trajectory closure (orbit-insertion closure, a stack-level item), and hull configuration (tiles, flaps, engines).

**Redundancy trade for 6 months (cryocooler supplier central, station-heritage battery, mast mid).** Required: 12 units (ceil(1,950 / 170)), each rated 170 W at 90 K (DERIVED count).

Label: units, added mass and payback DERIVED; verdicts YES / NO.

| Case | Units | Added incl. MLI, wings, housekeeping, mast (t) | Full ZBO after 1 failure | Full ZBO after 2 failures | Payback, full added (days) |
|---|---|---|---|---|---|
| N | 12 | 4.039 | **NO** | **NO** | 6.73 |
| **N+1** | **13** | **4.124** | **YES** | **NO** | 6.87 |
| **N+2** | **14** | **4.209** | **YES** | **YES** | 7.01 |

N+1 saves 0.085 t (85 kg) against N+2 (DERIVED). Power, battery and radiator do not change between N+1 and N+2 (spares add mass, not running power).

**Fill-timing note against the 31-day demonstrated floor (24 Dec 2026).** Section 5 (fill counts, written in Rev 1.4) gives the visit counts; no fill schedule is locked. The figures below compare fill duration against the 31-day ground-tested floor for context only — not because coolers are scheduled to stop or be swapped at day 31. Using §6.1's 15–17 tanker launches for a full 1,500 t depot fill, completing the fill and transferring propellant to a departing Ship inside 31 days requires launching a tanker every **1.8 to 2.1 days** (3.5–4 tanker flights per week), a Starship cadence SpaceX has not yet demonstrated. At a slower cadence of 1 tanker per week, the fill alone takes **15–17 weeks (~3.5 to 4 months)**, beyond the 31-day ground-tested floor (meaning the coolers would be running in their unproven bonus regime during fill). Conversely, once multi-pad rapid cadence is achieved, a single fill-and-depart campaign fits inside the 31-day demonstrated floor — and 31 days (744 h) is where the NASA stopped the SMiRF CryoFILL ground test, not a demonstrated wear-out failure.

**Redundancy & on-orbit cooler replacement:** N+2 (14 coolers installed, 12 running, 2 spares) covers up to 2 unit failures without swap-out (N+1 covers 1 failure); no one-month swap-out is planned or implied. Actual **on-orbit cooler swap-out / replacement is not yet designed in (UNKNOWN)**.

**Solar derate at 6 months.** The model carries one lumped end-of-life factor F_EOL = 0.90 (5-year LEO radiation and thermal-cycle derate); there is no annual degradation rate in the model. Booked: full 5-year derate kept at 6 months (conservative), spare 21.094 kW. Sensitivity only, 10 % 5-year loss spread linearly: spare 24.272 kW. Bound, no EOL derate: spare 24.584 kW. F_EOL = 0.90 ASSUMED (lumped model factor); spare figures DERIVED.

6-month savings and payback: see §6.3.

### 3.6 Ship Station: roll-out solar array physical deployment sequence and mast mechanical catch (Rev 1.0, working baseline, not locked)

Source: Ship Station roll-out solar array deployment sequence study, Rev 1.0 (22 Dec 2026, local only). The deployment diagram from that study is local only and is not embedded here. Geometry only; no deployment dynamics.

**Wing geometry.** roll-out solar array: deployed length 19.4 m, stowed width 3.1 m, 331 kg and 28 kW BOL per wing (PUBLISHED, solar-array supplier data sheet v1, 10-2-2025); two wings 662 kg, 56.0 kW BOL. Alternate mass ~600 kg per wing (PUBLISHED (secondary report), secondary source): conflicts with solar-array supplier, **UNKNOWN** which is right. Stowed roll diameter 0.536 m (ASSUMED (engineering estimate); published value **UNKNOWN**). Deployed width 6.0 m is the NASA station roll-out solar array figure; whether it applies to roll-out solar array is **UNKNOWN**. Booms: high-strain composite slit-tube booms deploy the wing on stored strain energy, no deployment motor (PUBLISHED).

**Payload envelope.** 8.00 m diameter dynamic envelope; cylindrical from station 0 to station 8; ogive from station 8 to the top at station 17.24 (PUBLISHED, Starship Users Guide Rev 1.0, March 2020, Fig. 4). Stations in metres from the aft end of the envelope.

**Gate summary:**

Label: gate figures DERIVED from the wing data and payload envelope above, except inputs labelled there; verdicts YES / NO / UNKNOWN.

| # | Gate | Verdict | Figure |
|---|---|---|---|
| 1 | roll-out solar array stowed width 3.1 m fits inside the 8.0 m payload envelope | **YES** | 3.1 m < 8.0 m |
| 2 | Two stowed wings + mast + strongback fit in the 8.0 m envelope with ≥ 0.5 m wall clearance | **YES** | Assembly 1.672 m × 0.736 m × 4.60 m; side clearance 3.164 m; corner clearance 3.065 m |
| 3 | Pez dispenser slot passes the stowed mast + two-wing assembly | **NO** | Assembly axial length 4.60 m vs slot height ~0.8 m; short by 3.80 m (bare 3.1 m roll: short by 2.30 m) |
| 4 | Clamshell door aperture meets the required side aperture | **UNKNOWN** | Required ≥ 5.60 m axial × ≥ 2.67 m wide; clamshell aperture not published |
| 5 | Jettisonable nose cap gives a forward opening that passes the assembly | **YES** | Opening needed 2.87 m across vs 8.0 m envelope at station 8; margin 5.13 m |
| 6 | Rigid aft-hinged mast reaches the required forward standoff out of the open nose | **NO** | Short by 3.5 m (blanket width along mast axis) or 0.5 m (edge-on) |
| 7 | Forward-hinge 180° flip reaches the required standoff | **YES** | Fits for hinge station ≥ 10.37 (width along axis) or ≥ 8.87 (edge-on) |
| 8 | Axial-forward deployment: 360° SADA rotation clears the 9.0 m hull and nose rim | **YES** | Aft blanket edge 0.500 m forward of the nose tip, constant over 360° |
| 9 | Side 90° swing-out clears the hull | **UNKNOWN** | Needs 0.5 m or 6.5 m standoff beyond the skin depending on blanket orientation; door conflict UNKNOWN |
| 10 | Open clamshell door free of clash / shadowing | **UNKNOWN** | Door size, hinge line and open angle not published |
| 11 | Forward flaps (if kept) free of clash / shadowing | **UNKNOWN** | Flap dimensions and retention UNKNOWN |
| 12 | Deployed wings axially overlap the radiator band | **NO** | Wing aft edge ≥ 9.74 m forward of the barrel start |
| 13 | Radiator view factor unaffected | **UNKNOWN** | Not modelled |
| 14 | Nose mast keeps a mid-body / aft tanker docking side clear | **UNKNOWN** | PASS only if the docking interface is mid-body or aft; docking location UNKNOWN |

**Rev 1.5 nose release: split nose cone (Decision-Log Entries 013–015, 26 Dec 2026).** The Rev 1.4 one-piece jettisoned nose cap above is replaced by a **split nose cone**: two separating fairing halves, seamed along the longitudinal plane. Both halves must clear completely before the solar arrays deploy (Entry 013). The solar arrays remain the **twin roll-out solar-array blankets** of Rev 1.4 (Entry 015 reversed Entry 014 back to roll-out blankets for fleet commonality with Booster Station).

- **Purpose:** the split nose cone is used **only** to open the forward bay and release the twin roll-out solar-array blankets. **It is not used for propellant docking or propellant transfer.** Docking and transfer are on the leeward side (§7.2).
- Stages 1 and 2 of the six-stage sequence above read, for Rev 1.5: Stage 1, both split nose-cone halves separate and move clear; Stage 2, the mast deploys forward only after both halves are clear. The v2 Block 3 clip shows a telescopic mast extension.
- Split-plane, separation mechanism, retention or disposal of the two halves, and clearance of the halves from the mast and blankets: **UNKNOWN**. The v2 Block 3 render scene uses an illustrative cut plane only.
- §3.6 gate 5 (forward opening passes the assembly) was computed for the one-piece cap opening. It is not recomputed for the split nose cone: **UNKNOWN** until checked.

**Update 27 Dec 2026, 2:47 PM AEDT — SUPERSEDED BY §3.7.10 (published 28 Dec 2026).** The Rev 1.5 split nose-cone note above, and the nose-cap / axial-forward mast deployment sequence in this section, are kept as the record. Under Craig Hoenderop's 27 Dec 2026 architecture revision, Ship Station **keeps the factory standard Starship nose cone intact** and the split nose cone is deleted for Ship Station. Both 3.1 m roll-out solar-array rolls are stowed inside the 8.0 m payload bay and fed out horizontally (letterbox orientation) through the existing leeward Pez payload door, then swung by twin C-arms to the rear third of the barrel. Gate 3 (Pez slot NO) compared the 3.1 m roll width with the slot height; in the letterbox orientation the slot height is compared with the roll diameter instead (§3.7.10). Booster Station Rev 1.7 is untouched and keeps its jettisonable split nose cone.
- §3.6 gate 14 and the clearance audit (tanker docking corridor): Rev 1.5 places the docking interface on the leeward side, mid-body and aft (§7.2), which meets the stated condition "mid-body or aft". Whether the deployed mast and blankets stay clear of a docked visiting Ship is still **UNKNOWN**.

**Door opening.** The Pez slot is a blunt **NO**: slot ~7.3 m wide × ~0.8 m high (third-party photo estimate, PUBLISHED (secondary report); not a SpaceX figure), and height is the limit. The Users Guide clamshell is built to close again for return to Earth. This orbital-depot variant stays on orbit and does not re-enter, so the door never has to close, and a one-time nose-cap release leaves no hinged door on the hull to clash with the mast or shadow the wings. The Ship Station active-cooling variant (Rev 1.8) is separate: it re-enters with a full-wrap tiled nose cap and the PEZ dispenser aboard. The cost is a jettison mechanism and a released nose cap as orbital debris or a controlled disposal item; both **UNKNOWN**.

**The mast mechanical catch.** A rigid mast hinged at its aft end and stowed inside the closed nose can reach forward only to the nose tip. The wing root plane must sit forward of the tip by 3.5 m (6.0 m blanket width lying along the mast axis) or 0.5 m (blanket edge-on). **NO** for a rigid aft-hinged mast.

**Closure (make it work).** Hinge the mast at its **forward** end, stow it aft of the hinge, and flip it 180° forward after the cap is released. Required mast length = standoff + (17.24 − hinge station); available stowed length aft of the hinge = hinge station. Geometry DERIVED.

Label: every figure in this table DERIVED.

| Hinge station (m) | Mast length needed, width along axis (m) | Available aft (m) | Fits |
|---|---|---|---|
| 8.0 | 12.74 | 8.0 | **NO** |
| 10.37 | 10.37 | 10.37 | **YES** |
| 11.0 | 9.74 | 11.0 | **YES** |
| 12.0 | 8.74 | 12.0 | **YES** |
| 13.0 | 7.74 | 13.0 | **YES** |

Alternatives: a telescoping mast, or a forward slide of at least the standoff (3.5 m or 0.5 m). Mechanism choice: **UNKNOWN**, awaiting design. Flip arc radius = mast length, e.g. 8.74 m for hinge station 12. Swept clearance during the flip itself: **UNKNOWN** (not simulated).

**Six-stage deployment sequence (working baseline: nose cap + axial-forward mast):**
- **Stage 0: Launch stowed and latched.** Both wings rolled, parallel to the mast spine on the Ship axis inside the 8.0 m payload bay, on the strongback. Launch locks (HDRMs) carry ascent loads. Lock type, count and bulkhead ring load rating: **UNKNOWN**. Stowed fit: **YES**.
- **Stage 1: Nose-cap release.** The nose cap forward of station 8 is released and moved clear. Opening 8.0 m vs 2.87 m needed: **YES**. Clamshell alternative: **UNKNOWN**. Pez slot: **NO**.
- **Stage 2: Mast deployed forward, clear of the hull.** Forward-hinged 180° flip out the open nose (hinge station ≥ 10.37 m, DERIVED), or telescoping mast / 3.5 m forward slide. The flip needs the nose shell forward of the hinge removed, which the nose-cap release does if the cut is at or aft of the hinge.
- **Stage 3: Wing yokes into a 180° opposed pair.** The two stowed rolls rotate outboard on their root yokes into a balanced port / starboard pair. Root offset from the mast axis 0.518 m (ASSUMED (engineering estimate) layout). Tip-to-tip span: 2 × 19.4 = **38.8 m** with roots on the axis; **39.836 m** with the 0.518 m root offsets. Yoke length along the span: **UNKNOWN**.
- **Stage 4: Composite booms unroll to 19.4 m, both wings.** Mandrel HDRMs release; stored strain energy in the slit-tube booms unrolls each blanket to 19.4 m. Both wings should unroll together so the pair stays balanced. Release timing and tip-whip: **UNKNOWN** (dynamics / FEA required). Base reaction loads on Ship Station's attitude control: **UNKNOWN**.
- **Stage 5: SADA sun-tracking and power cut-in.** The SADA turns the pair about the mast axis. Aft blanket edge 0.500 m forward of the nose tip over the full 360°: clears hull and nose rim, **YES**. Swept tip radius 19.918 m; swept inner radius 0.518 m.

**Clearance audit.** Wings sit forward of the nose tip; nose envelope taper 9.24 m; wing aft edge ≥ 9.74 m forward of the barrel start, so no axial overlap with the radiator band (3.681 m full wrap / 7.362 m leeward half wrap): overlap **NO**. Radiator view factor to deep space: **UNKNOWN**. Tanker docking corridor: **UNKNOWN**; PASS only if the tanker docking interface is mid-body or aft, and that location is UNKNOWN (§8.1 item 2).

**Mechanical UNKNOWN items:**
1. roll-out solar array stowed roll diameter (published); 0.536 m is an ASSUMED (engineering estimate). UNKNOWN.
2. roll-out solar array deployed width; 6.0 m is the NASA station roll-out solar array figure (PUBLISHED for the station array; applicability UNKNOWN).
3. roll-out solar array mass: 331 kg (solar-array supplier, PUBLISHED) vs ~600 kg (secondary source, PUBLISHED (secondary report)); which is right UNKNOWN.
4. roll-out solar array root yoke, canister, HDRM bolt pattern and SADA interface dimensions. UNKNOWN.
5. roll-out solar array deployment rate-control device and deployment time. UNKNOWN.
6. Mast, hinge, strongback and yoke dimensions (ASSUMED (engineering estimate) used). UNKNOWN.
7. Clamshell door aperture size, hinge line and open angle. UNKNOWN.
8. Pez slot size is a photo estimate, not SpaceX published. UNKNOWN.
9. Starship Block 2/3 payload-bay bulkhead ring load ratings. UNKNOWN.
10. Mast deployment torque, boom release shock, tip-whip and base reaction dynamics (FEA required). UNKNOWN.
11. Swept clearance during the 180° mast flip (not simulated). UNKNOWN.
12. Forward flap dimensions and retention. UNKNOWN.
13. Radiator band axial position and view-factor effect. UNKNOWN.
14. Tanker docking interface location. UNKNOWN.
15. Nose-cap jettison mechanism, cut plane and disposal of the released cap. UNKNOWN.

---

### 3.7 Ship Station: twin-skin architecture and rescaled ZBO mass and power (Rev 1.5, 27 Dec 2026)

**Status:** Published Rev 1.5 (28 Dec 2026); working baseline, not locked. **Craig Hoenderop** | Ship Station — Orbital Depot, Rev 1.5.

**Decision basis (LOCKED by Craig Hoenderop, 27 Dec 2026, 9:54 AM AEDT).** Ship Station — Orbital Depot is a **one-way permanent orbital depot**: no reentry, no TPS heat-shield tiles, no aero flaps. Booster Station Rev 1.7's concentric second-skin architecture (same standoffs, MLI, modular outer skin, active 90 K cryocoolers and roll-out solar wings) is carried straight across onto Ship Station Block 3 (1,600 t, split nose cone, eclipse / shadow-only refueling), rescaled to the Ship tank-barrel geometry. The lock covers the one-way depot role and the carry-over direction. The rescaled figures below are DERIVED working values for review, not locked.

**Compressor update (LOCKED by Craig Hoenderop, 27 Dec 2026, 10:00 AM AEDT).** Ship Station uses the **same consolidated 1 kW reverse-turbo-Brayton compressor configuration** as Booster Station Rev 1.7 §2.9 / §3.12, with the forward-deck ORU provision and the independent sealed heat-pipe radiator panels (Option 3). The earlier 170 W-class cooler rows are kept only as a **SUPERSEDED** reference.

**Primary plant lock (LOCKED by Craig Hoenderop, 27 Dec 2026, 10:03 AM AEDT).** **3 + 2 × 1 kW** consolidated reverse-turbo-Brayton compressors (N+2, two-failure survival, 7.404 t nominal / 7.905 t conservative total added mass) is the **primary working baseline** Ship Station thermal plant. **3 + 1 × 1 kW** is kept as the lighter N+1 sensitivity.

**Calculation:** `calc_twin_skin_ship.py`, results `calc_twin_skin_ship_results.json` (this folder). The script reproduces the Booster Station Rev 1.7 twin-skin masses and standoff leak, and the Rev 1.5 §2.4 / §3.4 Ship Station ZBO, solar, battery and radiator figures, before rescaling.

#### 3.7.1 Booster Station Rev 1.7 parameters carried over

Sources: Booster Station Rev 1.7 draft §2.6, §3.9–§3.11; Booster Station twin-skin hull study Rev 0.1 and engine-count sweep summary (local).

| Parameter | Booster Station Rev 1.7 value | Label |
|---|---|---|
| Live scope | Barrel-only twin skin on the 1,763 m² cryogenic tank barrel; forward end left without an outer skin | DERIVED (Rev 1.7 live baseline) |
| Outer skin | White-coated **0.40 mm** two-way beaded / dimpled **316H** stainless steel, +8 % developed area, +10 % overlap / seams | DERIVED (study basis) |
| Outer-skin temperature | **224.5 K** orbit average, white coating with radiator optics (α 0.12 / ε 0.79); bare 316H **360.4 K**, which raises the shield-stack leak about 7.1× | DERIVED |
| Standoffs | Standalone **G10 glass-epoxy M6** posts, **250 mm** grid, **40 mm** post length (mass basis), 28,208 points on 1,763 m² | DERIVED; hardware allowances ASSUMED |
| Standoff conduction | **0.0302 W** each at a **35 mm** conduction path; 987 W on the 2,044 m² full-coverage basis; 50 mm path sensitivity 691 W | DERIVED |
| Cavity | **35–50 mm** vented vacuum cavity; Schematic 1 drawn at 42 mm; 0.5–1.0 mm aft-shingled lap seams vent the cavity, no discrete vent valves | ASSUMED range (study basis) |
| MLI | Existing **30-layer** reflective foil radiation-shield stack kept inside the cavity, threaded over the standoffs; inner layers perforated | DERIVED (Rev 1.6 blanket) |
| Domes | 30-layer MLI on the forward and aft tank domes, no outer skin on the domes | DERIVED (Rev 1.7 §2.9, §3.11) |
| Barrel-only added mass | Skin 6.702 t + standoffs 0.341 t = **+7.04 t** | DERIVED |
| Cryocoolers (SUPERSEDED 27 Dec 2026, 10:00 AM AEDT) | Active 90 K coolers, 170 W class, 85 kg each including flight electronics; LOX side 7.647 W/W at 90 K, LCH4 side 5.525 W/W at ~111.7 K | PUBLISHED (flight projection) / DERIVED |
| Consolidated compressors (§2.9, §3.12.6) | 90 K reverse-turbo-Brayton, **1 kW** class, **180 kg** per unit nominal / **220 kg** conservative (160–220 kg/unit, ~180 kg/kW including inverter and recuperator); Booster preferred 4 + 1 × 1 kW, N+2 option 4 + 2 × 1 kW | ASSUMED / DERIVED (Booster reconciled 10-year dry-mass record) |
| Compressor input power | Exact 1–2 kW 90 K flight turbo-Brayton specific power **UNKNOWN**; Booster held the Rev 1.6 blended 6.729 W/W | UNKNOWN; held value DERIVED |
| Deck mount + ORU frame (§2.9) | Forward bulkhead deck structural mount + modular robot-swap ORU frame: 20 % of installed compressor mass nominal / 30 % conservative (Booster 4 + 1: +0.180 / +0.330 t; 4 + 2: +0.216 / +0.396 t) | DERIVED from ASSUMED structural fraction |
| Radiator (§3.12.4, Option 3) | Independent sealed heat-pipe radiator panels bonded to an armoured dual condenser manifold behind the 0.40 mm 316H twin skin; Booster 209.1 m² = 1.782 t nominal, 214.0 m² = 2.025 t conservative, against the 194.52 m² pumped band | DERIVED from ASSUMED unit masses |
| Solar wings | Twin roll-out wings, 19.4 m, 28 kW BOL and 331 kg each, 56.0 kW BOL for two | PUBLISHED |
| Radiator | 90 K radiator band, full 360° wrap on the 9.0 m barrel | DERIVED |

Not reconciled in Booster Station Rev 1.7 and carried as **UNKNOWN**: the 40 mm post length against the 35 mm conduction path; shield perforation ratio; white coating, lap-seam fasteners and perforation mass; radiator placement relative to the outer skin.

#### 3.7.2 Ship Station geometry used

| Item | Value | Label |
|---|---|---|
| Diameter | 9.0 m | PUBLISHED |
| MLI area, barrel + both domes | 950 m² | DERIVED (Rev 1.5 §2.1) |
| Tank barrel length | 14.7 m LOX + 10.9 m LCH4 = **25.6 m** | PUBLISHED (secondary report), Block 2 basis, recorded in Rev 1.5 §2.1 |
| Tank barrel area | π × 9.0 × 25.6 = **723.8 m²** (recorded as 724 m²) | DERIVED |
| Dome area inside the 950 m² | 226.2 m² | DERIVED |
| Block 3 tank barrel length and height | **UNKNOWN** (Rev 1.5 §1.1, §8.6 items 2–3). Not fabricated. | UNKNOWN |
| Block 3 MLI area against 950 m² | **UNKNOWN** (Rev 1.5 §8.6 item 3) | UNKNOWN |

Primary case: barrel-only twin skin, the Booster Station Rev 1.7 live scope, on the 723.8 m² tank barrel recorded in Rev 1.5. Both domes keep their 30-layer MLI with no outer skin, matching Booster Station and the 14 Dec 2026 dome-wrap baseline.

#### 3.7.3 Rescaled twin-skin mass and heat leak

Twin-skin mass uses the Booster Station study basis: area × 0.40 mm × 8,000 kg/m³ × 1.10 overlap × 1.08 beaded developed area; standoffs at one per 0.0625 m², 12.09 g each including clip and base allowances.

| Item | Rev 1.5 single-skin baseline | **Primary: barrel-only twin skin, 723.8 m²** | ASSUMED sensitivity: barrel scaled by 1,600/1,500, 772.1 m² | Sensitivity: full 950 m² |
|---|---|---|---|---|
| Outer skin | — | **2.752 t** | 2.935 t | 3.612 t |
| G10 M6 standoffs | — | **11,581 points, 0.140 t** | 12,353 points, 0.149 t | 15,200 points, 0.184 t |
| **Twin-skin added mass** | — | **2.892 t** | 3.085 t | 3.795 t |
| Standoff conduction, 35 mm path | — | **349.5 W** | 372.8 W | 458.7 W |
| Standoff conduction, 50 mm path | — | 244.7 W | 261.0 W | 321.1 W |
| MLI + attachments (950 m² × 1 W/m² + 1 kW) | 1.950 kW | 1.950 kW | 1.950 kW | 1.950 kW |
| **Total heat leak** | **1.950 kW** | **2.300 kW** | 2.323 kW | 2.409 kW |
| Passive boil-off equivalent (280.8 kJ/kg) | 0.600 t/day | 0.708 t/day | 0.715 t/day | 0.741 t/day |

Labels: primary and full-950 columns DERIVED from Rev 1.5 recorded geometry and the Booster Station study basis; the load-scaled column is ASSUMED (a load-ratio scaling, **not** a Block 3 dimension). MLI flux 1 W/m² and attachments 1 kW ASSUMED (Rev 1.5 §3.2). Standoff conduction is added on top of the 1 kW attachments allowance, as in Booster Station Rev 1.7 §3.10.

#### 3.7.4 Rescaled ZBO plant: consolidated 1 kW reverse-turbo-Brayton compressors (primary case, 2.300 kW, housekeeping 1.5 kWe on the ZBO wings)

**Update (27 Dec 2026, 10:00 AM AEDT lock).** The plant is re-sized on the consolidated 1 kW reverse-turbo-Brayton compressors of Booster Station Rev 1.7 §2.9 / §3.12, with the same unit mass, mount fraction and sealed heat-pipe radiator basis. Power, battery and required radiator area use the same Ship Station model as §2.4 and §3.4 (station-heritage battery, housekeeping 1.5 kWe on the same wings, BOL factor 2.39103). Compressor input power is set by the heat lifted, not by installed capacity, so it does not change with the number of spares.

| Item | Sensitivity: 3 + 1 × 1 kW (N+1, lighter) | **PRIMARY: 3 + 2 × 1 kW (N+2), locked 27 Dec 2026, 10:03 AM AEDT** | SUPERSEDED reference: 14 + 2 × 170 W | Label |
|---|---|---|---|---|
| Running lift capacity | **3.0 kW** on 2.300 kW | 3.0 kW on 2.300 kW | 14 × 170 W = 2.38 kW | DERIVED |
| Thermal margin, all running units | **+30.5 %** | +30.5 % | +3.5 % | DERIVED |
| After 1 unit failure | 3.0 kW: **holds** | 3.0 kW (4 installed, 3 needed): holds | holds (2 spares) | DERIVED |
| After 2 unit failures | 2.0 kW: **does not hold** (short by 0.300 kW) | 3.0 kW: **holds** | holds | DERIVED |
| Compressor electrical input | **15.447 kWe** | 15.447 kWe | 15.447 kWe | DERIVED; specific power of the 1 kW class UNKNOWN, held at the Ship blended 6.717 W/W (Booster held 6.729 W/W: 15.473 kWe) |
| Compressors, mass | **0.720 t** nominal / 0.880 t conservative (4 × 180 / 220 kg) | 0.900 t / 1.100 t (5 units) | 1.360 t (16 × 85 kg) | ASSUMED / DERIVED (Booster unit mass) |
| Deck mount + ORU frame | **0.144 t** nominal / 0.264 t conservative | 0.180 t / 0.330 t | — | DERIVED from ASSUMED fraction |
| Required BOL array, ZBO + housekeeping | **40.520 kW** | 40.520 kW | 40.520 kW | DERIVED |
| Roll-out solar wings | **2 = 56.0 kW BOL** | 2 = 56.0 kW BOL | 2 = 56.0 kW BOL | wing rating PUBLISHED |
| Spare BOL on 2 wings | **15.480 kW (27.64 %)**: **YES** | 15.480 kW (27.64 %): YES | 15.480 kW (27.64 %): YES | DERIVED |
| Eclipse battery, ZBO + housekeeping | **42.866 kWh, 0.564 t** | 42.866 kWh, 0.564 t | 42.866 kWh, 0.564 t | DERIVED |
| Required rejection area (pumped-band model, incl. housekeeping heat) | 121.036 m² | 121.036 m² | 121.036 m², 0.867 t, 4.281 m axial | DERIVED |
| **360° sealed heat-pipe radiator, nominal** | **130.107 m², 1.109 t, 4.602 m axial** | same | — | DERIVED from ASSUMED unit masses |
| 360° sealed heat-pipe radiator, conservative | 133.156 m², 1.260 t, 4.709 m axial | same | — | DERIVED from ASSUMED unit masses |
| Radiator fit | 4.602–4.709 m axial against the 25.6 m recorded tank barrel: **YES** by length; axial placement UNKNOWN | same | — | DERIVED |

- Sealed heat-pipe radiator basis: the required pumped-band area is multiplied by the Booster Option 3 spare-area factor (209.1 / 194.52 = 1.0749 nominal; 214.0 / 194.52 = 1.1001 conservative) and by the Booster Option 3 booked mass per m² including the armoured header (8.522 kg/m² nominal; 9.463 kg/m² conservative). Scaling the header with area is ASSUMED.
- Because there are no TPS tiles, the radiator is the **full 360° wrap**. The leeward 180° half-wrap option in §2.4 (kept for the case where tiles stay) no longer applies.
- Solar margin is unchanged by the compressor change, because the electrical input depends on the heat lifted. Two wings still cover ZBO + housekeeping at beginning of life with 15.480 kW BOL spare.

#### 3.7.5 Added-mass rollup (primary case, station-heritage battery, mast mid 0.25 t)

| Item | Rev 1.5 single-skin baseline (t) | Sensitivity 3 + 1 × 1 kW, nominal (t) | Sensitivity 3 + 1 × 1 kW, conservative (t) | **PRIMARY 3 + 2 × 1 kW, nominal / conservative (t)** | SUPERSEDED 14 + 2 × 170 W (t) | Label |
|---|---|---|---|---|---|---|
| 30-layer MLI, 950 m² | 0.708 | 0.708 | 0.708 | 0.708 / 0.708 | 0.708 | DERIVED |
| Twin skin: outer skin + standoffs | — | 2.892 | 2.892 | 2.892 / 2.892 | 2.892 | DERIVED |
| Coolers / compressors | 1.190 | 0.720 | 0.880 | 0.900 / 1.100 | 1.360 | DERIVED / ASSUMED |
| Deck mount + ORU frame | — | 0.144 | 0.264 | 0.180 / 0.330 | — | DERIVED from ASSUMED |
| Broad-area-cooling tube network | 0.139 | 0.139 | 0.139 | 0.139 / 0.139 | 0.139 | ASSUMED (engineering estimate) |
| 2 roll-out solar wings | 0.662 | 0.662 | 0.662 | 0.662 / 0.662 | 0.662 | PUBLISHED |
| Eclipse battery, ZBO + housekeeping | 0.486 | 0.564 | 0.564 | 0.564 / 0.564 | 0.564 | DERIVED |
| Radiator | 0.773 (pumped band) | 1.109 (sealed heat-pipe) | 1.260 (sealed heat-pipe) | 1.109 / 1.260 | 0.867 (pumped band) | DERIVED |
| Mast + SADA + harness, mid | 0.250 | 0.250 | 0.250 | 0.250 / 0.250 | 0.250 | ASSUMED (engineering estimate) |
| **Total added incl. MLI** | **4.209** | **7.188** | **7.619** | **7.404 / 7.905** | **7.442** | DERIVED |

- **Primary 3 + 2 × 1 kW** against the Rev 1.5 single-skin baseline: **+3.195 t** nominal / +3.696 t conservative. DERIVED.
- Lighter sensitivity 3 + 1 × 1 kW against the Rev 1.5 single-skin baseline: +2.979 t nominal / +3.410 t conservative. DERIVED.
- **Primary 3 + 2 × 1 kW** against the superseded 170 W twin-skin row (7.442 t): **−0.038 t** nominal / +0.463 t conservative. DERIVED.
- Lighter sensitivity 3 + 1 × 1 kW against the superseded 170 W twin-skin row: −0.254 t nominal / +0.177 t conservative. DERIVED.
- Payload check, primary 3 + 2 × 1 kW nominal: 7.404 t = 18.15 % of 40.8 t and 15.42 % of 48.0 t; spare 33.40 t against 40.8 t. **YES** by payload margin. DERIVED. Trajectory / orbit-insertion closure: **UNKNOWN**, as in §2.4.
- Not booked, **UNKNOWN**: white coating, lap-seam fasteners, shield perforations, modular panel joints and close-outs, twin-skin end rings at the barrel ends, extra condenser-header plumbing. Same unbooked items as Booster Station Rev 1.7 §2.6 and §3.12.

#### 3.7.6 Engineering catches and unknowns for Craig Hoenderop's review

1. **Block 3 barrel geometry: UNKNOWN.** The rescale uses the Rev 1.5 recorded Block 2 tank-barrel lengths (14.7 m + 10.9 m). If the Block 3 tank barrel is longer, twin-skin mass and standoff leak grow in proportion to barrel area. The load-scaled sensitivity (7.646 t added) is an ASSUMED bracket only.
2. **Split nose cone and forward end interface: UNKNOWN.** The barrel-only outer skin stops at the forward end of the tank barrel. How it closes against the payload-bay barrel and the split nose-cone separation plane, and whether the payload-bay barrel carries any outer skin, is not designed. The split nose cone is jettisoned on orbit, so the forward dome MLI then faces space, as with the Booster Station jettisoned nose fairing.
3. **Header tanks: UNKNOWN.** Rev 1.5 §2.1 records that the header tanks sit at the nose / payload-bay tip, and whether they fall inside the 950 m² wrapped area is not established. With the split nose cone released, header-tank insulation needs a check.
4. **TPS tile and flap mass credit: UNKNOWN.** Rev 1.5 §2.4 records no verified mass for TPS tiles, flaps or engines. A one-way depot removes tiles and flaps, but no removal credit is computed, so the net mass change (credit against the +3.233 t twin-skin delta) is UNKNOWN. Engines: whether they stay for station-keeping or deorbit is not decided here.
5. **Ascent loads still apply.** One-way means no reentry, but the depot still flies to orbit once, so the outer skin still sees ascent aerodynamic and acoustic loads. The Booster Station flutter screening (299 Hz, margin 71 at 250 mm) is on the same grid and gauge, but it is not re-run for the Ship.
6. **Outer skin must be white-coated.** A bare 316H outer skin runs about 360 K and would raise the standoff leak on the Ship barrel from 349.5 W to about 731 W, and the shield-stack leak about 7.1× (Booster Station Rev 1.7 §3.9.1). Coating mass: UNKNOWN.
7. **Radiator on the twin skin: UNKNOWN.** Whether the 360° band sits on the outer skin or replaces part of it, and the band's axial position, is UNKNOWN (also open on Booster Station).
8. **Leeward docking clearance: UNKNOWN.** The outer skin adds about 35–50 mm to the barrel radius plus the beading profile (4.63 mm). Clearance to the leeward docking interface, QD plate and visiting Ship is not checked (Rev 1.5 §8.6 item 9).
9. **Long life.** A permanent depot points to the Booster Station 10-year studies: battery cycle life and wing degradation. Not applied here; the figures above keep the Rev 1.5 5-year 0.90 end-of-life basis.
10. **Scope note.** The Preamble scope text carried from earlier revisions says nothing is carried over from the Booster Station design. The 27 Dec 2026 lock supersedes that for the twin-skin thermal architecture only.
11. **Second-failure tolerance.** Resolved by the 10:03 AM AEDT lock: the primary 3 + 2 × 1 kW plant holds 3.0 kW after two failures. The lighter 3 + 1 × 1 kW sensitivity does not (2.0 kW left against the 2.300 kW leak).
12. **Compressor specific power: UNKNOWN.** The 1 kW reverse-turbo-Brayton input is held at the blended 170 W-class value, as Booster Station did. If the real 1 kW unit draws more per watt lifted, solar, battery and radiator grow.
13. **Forward-deck mounting on Ship: UNKNOWN.** Booster Station mounts the compressors on the 9 m forward bulkhead deck inside its jettisoned nose fairing. On Ship Station the forward end carries the split nose cone and the stowed roll-out wings, so compressor deck location, mount mass and clearance to the wing deployment are not checked.
14. **Heat-pipe working fluid in eclipse: UNKNOWN.** The Booster radiator trade notes that ammonia freezes at 195.4 K, near the band temperature, so the sealed heat-pipe fluid and freeze margin are open.

---

#### 3.7.7 Compressor mounting location and sealed heat-pipe freeze check (27 Dec 2026, updated 11:56 AM AEDT lock)

**Mounting lock (LOCKED by Craig Hoenderop, 27 Dec 2026, 11:56 AM AEDT).** The **3 + 2 × 1 kW** consolidated reverse-turbo-Brayton compressors are mounted on a **mid-body ring near the common dome**: clear of the forward split nose cone and the stowed roll-out solar wings, with the shortest cold lines to both the LOX and LCH4 tanks. The earlier screening of the forward deck and aft skirt is kept below as the record.

**Update 27 Dec 2026, 2:47 PM AEDT — SUPERSEDED BY §3.7.10 (published 28 Dec 2026).** The 11:56 AM AEDT mid-body ring mounting lock above, and the locked-layout table below, are kept as the record. Under Craig Hoenderop's 27 Dec 2026 architecture revision, all five 3 + 2 × 1 kW compressors move off the exterior mid-body ring and are stowed inside the 8.0 m payload bay on the forward bulkhead deck, with the factory standard nose cone retained. This removes the protruding mid-body pods and the ascent aero / max-Q buffeting issue at the ring. The forward-deck row above ("Not selected") listed sharing the bay with the stowed wings and split-nose separation loads as reasons against; the split nose cone is now deleted for Ship Station, but bay fit, forward-dome heat leak, closed-bay thermal environment and fluid feedthrough routing to the exterior radiator band are UNKNOWN (§3.7.10). The sealed heat-pipe freeze calculation below still applies to the exterior radiator band, which stays on the exterior barrel.

| Location | For | Against | Status |
|---|---|---|---|
| Forward nose / payload-bay deck (Booster-style) | Same deck concept as Booster Station; short cable run to the forward solar wings | Shares the bay with the stowed wings, mast and SADA; split-nose separation loads and debris path cross this volume | Not selected |
| **Mid-body ring near the common dome** | Clear of the split nose cone and wing deployment; close to both LOX and LCH4 tanks, short cold lines | See clearance checks below | **LOCKED** (27 Dec 2026, 11:56 AM AEDT) |
| Aft thrust skirt / engine bay | Clear of nose deployment; aft access for ORU swap | Long cold lines forward to the tanks | Not selected |

**Locked layout: 3 + 2 × 1 kW ORU pods on the mid-body common-dome ring.**

| Check | Result | Label |
|---|---|---|
| Pod count | 5 ORU pods (3 running + 2 spare), 180 kg nominal / 220 kg conservative each; compressor mass 0.900 / 1.100 t; mount + ORU frame 0.180 / 0.330 t | DERIVED (Booster Rev 1.7 unit mass) |
| Ring circumference at 9.0 m | 28.274 m; even pitch 5.655 m per pod if all five are spaced evenly | DERIVED |
| Twin-skin build-up outside the 9.0 m tank wall | cavity 35–50 mm + 0.40 mm skin + 4.63 mm beading profile = **40.0–55.0 mm** radial; outer diameter **9.080–9.110 m** | DERIVED (Booster twin-skin study dimensions) |
| Pod mounting | Pods mount on brackets outside the twin skin, or in a local twin-skin cut-out. Bracket penetrations through the outer skin, cavity and MLI add conduction leak: **UNKNOWN**, not booked | UNKNOWN |
| Common-dome axial station | Tank stations and lengths on Block 3: **UNKNOWN** (Rev 1.5 Figure 2 note). Ring axial station: UNKNOWN | UNKNOWN |
| Radiator band adjacency | Band 130.107 m², 4.602 m axial nominal (4.709 m conservative). Whether the band sits beside the ring or the ring interrupts the band: UNKNOWN. If the ring displaces band area, the band must extend axially; axial room on the 25.6 m recorded barrel is available (DERIVED by length) | UNKNOWN / DERIVED |
| Leeward docking corridor | Leeward face carries the twin centre downrunners (clocks 167° / 193°, x = 2.4–35.0 m, model values) and the forward drogue pair (clocks 140° / 220°, x ≈ 34.5 m). Pods on the leeward arc would sit in the visiting-Ship approach corridor. Place the five pods on the windward and side arcs, clear of clocks ~140°–220°, unless a clearance check shows otherwise | Clock and station values ASSUMED (render model); clearance UNKNOWN |
| ORU swap access | Robot swap needs clear radial access to each pod; visiting Ship proximity at the leeward side favours non-leeward pods | ASSUMED (engineering judgement) |

**Sealed heat-pipe freeze calculation, LEO eclipse (calc_eclipse_heatpipe.py, results calc_eclipse_heatpipe_results.json).**

Model: 400 km circular LEO, period 92.41 min, **eclipse 36.05 min** (DERIVED, same T_ECL_S as the Ship ZBO model). Band 130.107 m² nominal. Running heat rejection 2.300 + 15.447 + 1.50 = **19.246 kW** (147.9 W/m²). Panel heat capacity 4.5 kg/m² × 900 J/kgK = 4,050 J/m²K (ASSUMED; low sensitivity 800 J/kgK). Earth view factors of a flat panel at 400 km: nadir 0.885, side 0.282, zenith 0.000; cylinder mean 0.345, matching the band-model FE 0.35 (DERIVED). Eclipse environment: Earth IR only (210 W/m² × view factor × ε 0.79); no sun, no albedo. Fin efficiency 1.00 used as the colder, conservative panel temperature; 0.85 shown as the band-model value.

Sunlit running reference: cylinder-mean band temperature while running in sunlight is **276.3 K** (282.9 K at fin efficiency 0.85), below the 288 K band-model design temperature (DERIVED).

**Case 1 — running in eclipse (3 × 1 kW running, 19.246 kW rejected).**

| Panel facing | Uniform flux on each panel, η 1.00 | η 0.85 | Label |
|---|---|---|---|
| Zenith / deep space | **239.7 K** | 249.7 K | DERIVED |
| Side | 256.8 K | 265.0 K | DERIVED |
| Nadir / Earth | 284.8 K | 290.9 K | DERIVED |
| Whole band at one temperature | 260.2 K | 268.1 K | DERIVED |

- Conservative band 133.2 m²: zenith 238.3 K (η 1.00). DERIVED.
- Running transient from 288 K at eclipse entry: zenith ends the eclipse at 250.1 K, nadir at 285.2 K. DERIVED.
- Minimum rejection to keep a zenith panel at the ammonia freeze point: 65.3 W/m², **8.50 kW** total, against 19.25 kW rejected. DERIVED.
- **Verdict: ammonia stays liquid on all running panels in eclipse**, coldest case 238.3 K, margin about 43 K.

**Case 2 — one idle panel in eclipse (failed or shut down, zero heat rejection), 36.05 min.**

| Start temperature | Zenith end of eclipse | Side end of eclipse | Nadir end of eclipse | Zenith crosses 195.4 K? |
|---|---|---|---|---|
| 288 K (nominal sunlit, task basis) | **206.5 K** (201.3 K low heat capacity) | 221.3 K | 249.9 K | **No** in one eclipse; crosses at **46.3 min** (41.1 min low heat capacity) |
| Sunlit running equilibrium (zenith 258.5 K, side 273.3 K, nadir 298.7 K) | **197.6 K** (193.2 K low heat capacity) | 217.6 K | 251.6 K | Nominal heat capacity: no, margin 2.2 K. **Low heat capacity: yes, at 34.0 min** |
| Eclipse running equilibrium (zenith 239.7 K) | **190.6 K** | — | 249.3 K | **Yes, at 30.9 min** |

Idle equilibrium temperatures: zenith **→ 0 K** (deep space, no input; reaches propylene / ethane freeze points after about 12.0 h / 11.0 h from 288 K); side **179.8 K**; nadir **239.3 K**. DERIVED.

**Prolonged safe-mode shutdown (plant off, idle panels, 200 orbits):** minimum panel temperature zenith **154.3 K**, side **196.8 K** (195.7 K low heat capacity), nadir 244.4 K. DERIVED.

| Fluid | Freeze point | Running in eclipse | Idle zenith, one eclipse | Idle zenith, safe mode | Idle side, safe mode | Idle nadir |
|---|---|---|---|---|---|---|
| Ammonia | 195.4 K (PUBLISHED handbook; Booster trade) | Liquid | Marginal: stays liquid from 288 K, freezes if start is colder or heat capacity lower | **Freezes** (154.3 K) | Marginal (195.7–196.8 K) | Liquid (239–244 K) |
| Propylene | about 87.9 K (PUBLISHED handbook order) | Liquid | Liquid | Liquid (154.3 K) | Liquid | Liquid |
| Ethane | about 90.4 K (PUBLISHED handbook order) | Liquid | Liquid | Liquid (154.3 K) | Liquid | Liquid |
| Ammonia + keep-alive heater to 205 K | — | Not needed | Needed on zenith and side panels | Needed | Needed | Not needed (nadir idle stays above 239 K) |

**Keep-alive heater to hold idle ammonia panels at 205 K in eclipse (DERIVED):**

| Item | Value |
|---|---|
| Zenith panel | **79.1 W/m²**; 47.5 Wh/m² per eclipse; about 2.6 kg station-heritage battery per m² |
| Side panel | 32.3 W/m² |
| Nadir panel | 0 W/m² (Earth IR keeps it above 205 K) |
| Share of the 360° band needing heat | 63.3 % |
| Whole band idle (safe mode) | band mean 36.1 W/m², **4.70 kW**, **2.83 kWh** per eclipse; battery nameplate 11.90 kWh, **156 kg** station-heritage |

**Fluid recommendation (working recommendation, not locked).** **Propylene** (or ethane) for the sealed heat-pipe panels. Ammonia stays liquid while the plant runs, but an idle zenith panel can freeze within one eclipse if it starts below about 288 K or has lower heat capacity, and it freezes in a prolonged safe-mode shutdown. Ammonia with keep-alive heaters is workable but needs up to 4.70 kW and about 156 kg of battery if the whole band goes idle in safe mode. Propylene and ethane carry heat less well than ammonia at 240–290 K; the resulting radiator area penalty is **UNKNOWN** and should be checked before the fluid is locked. A zenith panel left idle for many hours trends toward deep space and would eventually pass even the propylene / ethane freeze points (about 11–12 h from 288 K); safe-mode cycling stays above them (154 K).

---

#### 3.7.8 Block 4 Ship length sensitivity (27 Dec 2026)

**Sources.** Proposed Block 4 Ship length **~70 m**: PUBLISHED (secondary report). Elon Musk, reported November 2026: "Starship V4 will be ~70m long, which is roughly a 40% length increase and allows >60% more propellant load". Wikipedia "SpaceX Starship", Block 4 section: the Ship would grow to around 70 m and carry 60 % more fuel. Block 3 Ship height **61 m**: PUBLISHED (secondary report), Wikipedia version comparison table. Block 2 Ship height **52.1 m**: PUBLISHED (secondary report), Rev 1.5 §1.1. Block 4 Ship propellant: **2,300 t** planned (Wikipedia table) against "around 2500" tons (Wikipedia text): the sources differ.

**Catch on the stated 40 % increase.** 70 / 52.1 = 1.344 (+34 % over Block 2), and 70 / 61 = 1.148 (+15 % over Block 3). Neither equals 40 %. DERIVED. Which reference the 40 % used is UNKNOWN.

**Block 4 tank barrel length: UNKNOWN.** No Block 4 tank-barrel length is published. The sensitivity scales the Rev 1.5 recorded tank barrel (25.6 m, 723.8 m²) by length or propellant ratios. All four columns are **ASSUMED scalings, not Block 4 dimensions**. Dome area (226.2 m²) is held constant because the diameter stays 9 m (ASSUMED). Plant: primary **3 + 2 × 1 kW** basis, N+2.

| Item | Length ratio 70 / 52.1 = 1.344 | Length ratio 70 / 61 = 1.148 | Propellant ratio 2,300 / 1,600 = 1.438 | Propellant ratio 2,500 / 1,600 = 1.563 |
|---|---|---|---|---|
| Scaled tank barrel length (m) | 34.40 | 29.38 | 36.80 | 40.00 |
| Scaled tank barrel area (m²) | 972.5 | 830.6 | 1,040.5 | 1,131.0 |
| MLI area, barrel + domes (m²) | 1,198.7 | 1,056.8 | 1,266.7 | 1,357.2 |
| Outer skin (t) | 3.697 | 3.158 | 3.956 | 4.300 |
| Standoffs, count / mass (t) | 15,560 / 0.188 | 13,290 / 0.161 | 16,648 / 0.201 | 18,096 / 0.219 |
| **Twin-skin mass (t)** | **3.885** | **3.318** | **4.157** | **4.518** |
| Standoff conduction, 35 mm (W) | 469.6 | 401.1 | 502.4 | 546.1 |
| **Total heat leak (kW)** | **2.668** | **2.458** | **2.769** | **2.903** |
| Compressors, running + spare | 3 + 2 × 1 kW | 3 + 2 × 1 kW | 3 + 2 × 1 kW | 3 + 2 × 1 kW |
| Running thermal margin | 12.4 % | 22.1 % | 8.3 % | 3.3 % |
| Compressor mass, nominal / conservative (t) | 0.900 / 1.100 | 0.900 / 1.100 | 0.900 / 1.100 | 0.900 / 1.100 |
| Compressor input (kWe) | 17.924 | 16.510 | 18.601 | 19.502 |
| Required BOL array incl. housekeeping (kW) | 46.44 | 43.06 | 48.06 | 50.22 |
| **Solar wings / spare BOL** | **2 / 9.56 kW (17.1 %)** | **2 / 12.94 kW (23.1 %)** | **2 / 7.94 kW (14.2 %)** | **2 / 5.78 kW (10.3 %)** |
| Eclipse battery (kWh / t) | 49.13 / 0.646 | 45.56 / 0.599 | 50.85 / 0.669 | 53.12 / 0.699 |
| **360° heat-pipe radiator, nominal (m² / m axial / t)** | **149.3 / 5.28 / 1.273** | **138.4 / 4.89 / 1.179** | **154.6 / 5.47 / 1.318** | **161.6 / 5.72 / 1.377** |
| 360° heat-pipe radiator, conservative (m² / m axial / t) | 152.8 / 5.41 / 1.446 | 141.6 / 5.01 / 1.340 | 158.2 / 5.60 / 1.497 | 165.4 / 5.85 / 1.565 |
| MLI mass (t) | 0.893 | 0.787 | 0.944 | 1.011 |
| **Total added mass, nominal / conservative (t)** | **8.865 / 9.389** | **8.031 / 8.542** | **9.265 / 9.795** | **9.797 / 10.334** |

Block 3 primary for comparison: total heat leak 2.300 kW, 3 + 2 × 1 kW, 2 wings with 15.480 kW spare (27.64 %), radiator 130.107 m² / 4.602 m / 1.109 t nominal, total added 7.404 t nominal / 7.905 t conservative.

- Labels: all Block 4 figures DERIVED from ASSUMED scalings of Rev 1.5 recorded geometry.
- In every Block 4 scaling, **3 + 2 × 1 kW** still covers the leak and survives two failures, but the running margin falls to 12.4 % (70 / 52.1), 22.1 % (70 / 61), 8.3 % (2,300 t) or 3.3 % (2,500 t). If the Block 4 leak passes 3.0 kW, a fourth running compressor (4 + 2 × 1 kW) is needed.
- **Two solar wings** still cover ZBO + housekeeping at beginning of life in every scaling, with spare falling to 9.56 kW (17.1 %), 12.94 kW (23.1 %), 7.94 kW (14.2 %) or 5.78 kW (10.3 %). Long-life degradation is not applied.
- The 360° radiator stays within the scaled barrel length in every case.
- Block 4 Ship dry mass, tank layout and MLI area: UNKNOWN.

---

#### 3.7.9 Zero-exposed-plastic UV and atomic-oxygen protection, and its mass penalty (27 Dec 2026, 12:11–12:12 PM AEDT direction)

**Craig Hoenderop** | Ship Station — Orbital Depot, Rev 1.5. Direction: Craig Hoenderop, 27 Dec 2026, 12:11–12:12 PM AEDT.

**Requirement.** No plastic or polymer surface is left exposed to space ultraviolet (UV) or atomic oxygen (AO) on the outside of Ship Station. Every space-facing surface is metal, inorganic coating, or inorganic woven glass:

1. **Barrel outer skin:** inorganic white coating (zinc-oxide potassium-silicate type) over the 0.40 mm beaded 316H twin skin. The coating is also required thermally (§3.7.6 item 6).
2. **Dome MLI:** inorganic white-coated woven-glass outer cover on the forward and aft dome blankets, as on Booster Station Rev 1.7 §2.9 / §3.12.6.
3. **Harnesses and seals:** metal-braided or inorganic sleeving on external harnesses; metal shrouds on docking and ORU seals.
4. **Solar wings:** UV/AO coatings are already inside the published 331 kg per wing.

Calculation: `calc_twin_skin_ship.py`, block `uv_ao_protection`. Coating basis: Booster Station Rev 1.7 coating mass and LEO degradation study, 26 Dec 2026, §1.2.

| Item | Basis | Mass | Label |
|---|---|---|---|
| Barrel area → beaded area | 723.8 m² × 1.08 | 781.7 m² | DERIVED |
| Inorganic white barrel coating, nominal | 781.7 m² × 0.279 kg/m² × 1.10 overspray | **+0.240 t** | DERIVED from PUBLISHED thickness and ASSUMED density |
| Inorganic white barrel coating, conservative | 781.7 m² × 1.10 lap × 0.369 kg/m² × 1.20 | **+0.381 t** | DERIVED from ASSUMED allowances |
| Dome MLI woven-glass outer cover | 226.2 m² × 0.15–0.25 kg/m² | **+0.034–0.057 t** | ASSUMED areal mass |
| Harness sleeving + docking / ORU seal shrouds | allowance | **+0.020–0.050 t** | ASSUMED |
| Solar wings | inside published 331 kg/wing | **+0.000 t** | PUBLISHED wing mass |
| **UV/AO protection total** | | **+0.294 t nominal / +0.487 t conservative** | DERIVED + ASSUMED |

**Dome cover check.** Rev 1.5 §2.1 gives the MLI areal mass as 0.745 kg/m², "the blanket with a bumper-strip allowance". No woven-glass outer cover is stated in that figure, so the dome cover is booked here as **additive** to the 0.708 t MLI mass (ASSUMED additive). If a later check shows the bumper-strip allowance already includes a cover, the +0.034–0.057 t is removed.

**Updated Ship Station totals, primary 3 + 2 × 1 kW plant:**

| Total added mass incl. MLI | Before UV/AO | UV/AO penalty | **After UV/AO** |
|---|---|---|---|
| Nominal | 7.404 t | +0.294 t | **7.697 t** |
| Conservative | 7.905 t | +0.487 t | **8.392 t** |

Block 4 sensitivity (§3.7.8), total added after UV/AO: length ratio 70/52.1 **9.242 / 10.007 t**; length ratio 70/61 **8.361 / 9.086 t**; propellant ratio 2,300/1,600 **9.664 / 10.448 t**; propellant ratio 2,500/1,600 **10.225 / 11.036 t** (nominal / conservative; DERIVED from ASSUMED scalings).

Open: lap-seam fastener mass (Booster books +0.022 t nominal / +0.212 t conservative on its larger barrel; not booked for Ship), shield perforation mass, and coating mass on twin-skin end rings: UNKNOWN.

#### 3.7.10 Factory nose cone, internal payload-bay stowage, and Pez-slot C-arm deployment (27 Dec 2026, 2:47 PM AEDT architecture revision)

**Status: Published Rev 1.5 (28 Dec 2026).** **Craig Hoenderop** | Ship Station — Orbital Depot, Rev 1.5. Architecture revision by Craig Hoenderop, 27 Dec 2026, 2:47 PM AEDT (relayed from the live voice call).

**Scope.** This revision applies to **Ship Station — Orbital Depot only**. **Booster Station Rev 1.7 is untouched**: Booster Station has no cargo bay, so it keeps its jettisonable split nose cone.

Earlier text is kept as the record and is not erased. Where this subsection changes an earlier item, that item carries a "SUPERSEDED BY §3.7.10" note: the Rev 1.5 split nose-cone note in §3.6, and the 11:56 AM AEDT mid-body ring mounting lock in §3.7.7. The supersession itself is pending Craig Hoenderop's direct sign-off to lock.

**1. Factory standard Starship nose cone retained; split nose cone deleted for Ship Station.**

- The **factory standard Starship nose cone stays intact** on Ship Station. The split nose cone of Decision-Log Entries 013–015 (26 Dec 2026) is **deleted for Ship Station**.
- Effect: the exterior nose aerodynamic mold line stays intact, and the nose-cap / split-nose-cone jettison mechanism is removed.
- Mass of the removed jettison mechanism: **UNKNOWN** (never booked separately in this draft), so no mass credit is taken.
- Booster Station Rev 1.7: untouched (no payload bay; retains its jettisonable split nose cone).

**2. Internal payload-bay stowage (8.0 m bay, PUBLISHED) on the forward bulkhead deck.**

| Item stowed in the payload bay | Figure | Label |
|---|---|---|
| Payload bay diameter | 8.0 m | PUBLISHED (§3.6 payload envelope) |
| Both roll-out solar-array rolls, stowed width | 3.1 m per roll | PUBLISHED (§3.6) |
| Stowed roll diameter | ~0.54–0.64 m | ASSUMED |
| All five 1 kW (3 + 2 × 1 kW) consolidated reverse-turbo-Brayton compressors | 0.900 t nominal / 1.100 t conservative | DERIVED (Booster Rev 1.7 unit mass, §3.7.7) |
| Mount + ORU frame for the five compressors | 0.180–0.330 t | ASSUMED / DERIVED (§3.7.7) |

- The five compressors move **off the exterior mid-body common-dome ring** (§3.7.7, locked 27 Dec 2026, 11:56 AM AEDT) and into the payload bay on the forward bulkhead deck. This removes the protruding mid-body ORU pods and so removes the protruding mid-body ascent aero / max-Q buffeting issue raised on 27 Dec 2026. Ascent aerodynamics of the earlier protruding ring was never calculated (Cd, drag delta, separation and aero-heating: UNKNOWN); with the pods inside the bay, the exterior barrel stays a smooth cylinder on ascent apart from the radiator band and other external features (DERIVED by layout, not analysed).
- Whether the PEZ dispenser hardware stays in the bay, and the bay volume left after stowing two rolls, five compressors, the C-arms and the forward-deck mounting: **UNKNOWN**.
- Forward bulkhead deck load rating and launch-lock design for the stowed rolls, compressors and C-arms: **UNKNOWN** (§3.6 mechanical UNKNOWN item 9).

**3. Pez-slot letterbox + twin C-arm deployment mechanism (Craig Hoenderop concept, 27 Dec 2026).**

- **Letterbox exit.** Both 3.1 m solar rolls are fed out **horizontally ("letterbox" orientation)** through the existing leeward Pez payload door.
  - Pez slot height: **~0.85–0.90 m** [DERIVED], photo-scaled against the 9.0 m barrel from `/workspace/records/flight-references/ref_Starship_PEZ_payload_door_open_JohnCargile_20261226.jpg`.
  - Pez slot width: **~7.3 m** [REPORTED] (third-party photo estimate; §3.6 records it as PUBLISHED (secondary report), not a SpaceX figure).
  - Vertical clearance on bare roll diameter (0.54–0.64 m): stated as **~0.16–0.36 m**. See the clearance check below.
  - Stowed canister + yoke stack height: **UNKNOWN**; must be verified **< 0.80–0.85 m** to clear the slot.
- **Rotation and swing.** After exit, the rolls rotate **90°**. Then **two C-arms, linked at the centre by an eyelet or ball joint and driven by a single lead-screw actuator**, extend and swing the solar wings around to the **rear third of the barrel**, clear of the two downrunners.
- **Self-locking.** The C-arms lock in the deployed position by **lead-screw thread non-back-drivability**. No separate latch is required.
- **Sun-pointing.** A **rotary axis** is added on the panels for LEO sun-pointing adjustment.

**Clearance check on the letterbox exit (DERIVED arithmetic on the figures above).**

| Slot height used | Roll diameter | Vertical clearance | Label |
|---|---|---|---|
| 0.85 m (low end of ~0.85–0.90 m) | 0.64 m | 0.21 m | DERIVED |
| 0.90 m (high end of ~0.85–0.90 m) | 0.54 m | 0.36 m | DERIVED |
| ~0.80 m (§3.6 earlier photo estimate) | 0.64 m | 0.16 m | DERIVED |

- **Discrepancy flagged:** the stated ~0.16–0.36 m clearance range only closes if the lower slot height is ~0.80 m (the earlier §3.6 estimate). On the ~0.85–0.90 m slot the bare-roll clearance is **~0.21–0.36 m**. Either way the bare roll clears on these ASSUMED diameters; the real limit is the stowed canister + yoke stack height, which is UNKNOWN.
- Roll width along the slot: 3.1 m (PUBLISHED) against ~7.3 m slot width (REPORTED) gives ~4.2 m spare if one roll passes at a time (DERIVED). Whether both rolls pass together, and the clearance needed for the canister, yoke and C-arm hardware beside the roll: **UNKNOWN**.
- §3.6 gate 3 recorded the Pez slot as **NO** for the stowed mast + two-wing assembly (4.60 m axial length) and noted the bare 3.1 m roll as "short by 2.30 m". That check compared the 3.1 m roll **width** with the slot **height**. In the letterbox orientation the 3.1 m width runs along the ~7.3 m slot width, and the slot height is compared with the roll diameter. Gate 3 is therefore not the governing check for this concept; the governing check is canister + yoke stack height (UNKNOWN).

**4. Exterior radiator and open items (UNKNOWN, to verify — leave nothing to chance).**

- The independent sealed heat-pipe radiator band (**4.60 m** axial, **130.1 m²**, **360°**; §3.7.4 / §3.7.7 values 4.602 m and 130.107 m² nominal) **stays on the exterior barrel**.
- Open items, all **UNKNOWN / pending verification**:
  1. **Stowed solar-roll canister + yoke stack height.** Must verify **< 0.80–0.85 m** to clear the ~0.85–0.90 m Pez slot. UNKNOWN.
  2. **Forward-dome heat leak and closed payload-bay thermal environment** with the factory nose cone closed and the 3 + 2 × 1 kW compressors running inside the bay. Routed to Allen for the thermal check. **Allen's results are recorded in §3.7.10 item 5 below.**
  3. **Fluid feedthroughs and manifold routing** (cryogenic and warm side) from the internal forward-bulkhead compressors to the exterior barrel radiator band and the tank heat exchangers, plus any thermal-conduction penalty and mass. UNKNOWN. The §3.7.7 reason for the mid-body ring was the shortest cold lines to both the LOX and LCH4 tanks; moving the compressors to the forward bulkhead lengthens those lines, and the penalty is not sized. Allen's thermal check specifies the feedthrough arrangement (item 5.4 c); its conduction penalty and mass remain UNKNOWN.
  4. **Twin C-arm structure:** structural mass, stiffness and launch-lock design of the two C-arms, the centre eyelet / ball joint, the single lead-screw actuator and the rotary sun-pointing drive. UNKNOWN, and **not yet booked** in the **7.697 t nominal / 8.392 t conservative** mass rollup (§3.7.9). The total added mass **will increase once these are sized**, partly offset by removing the split-nose-cone jettison mechanism and the exterior mid-body ORU ring shroud (both offsets UNKNOWN; no credit taken).
  5. **Solar wing shading, plume and docking clearance** at the rear-third barrel station. UNKNOWN. Related: the leeward face carries the twin centre downrunners (clocks 167° / 193°, x = 2.4–35.0 m, ASSUMED render-model values, §7.2); the rear-third station and its clearance to the downrunners, radiator band and visiting Ship are not checked.
  6. **Lead-screw self-locking under launch vibration and thermal cycling**, and the rotary-axis drive: UNKNOWN.
  7. **Pez door operation on orbit** (door drive, opening and whether it stays open after deployment): UNKNOWN. The door's inward-upward swing-arc / retract keep-out volume is a hard internal packaging constraint (item 6).
  8. **Compressor heat rejection inside the closed bay** and compressor service / ORU swap access through the closed nose: bay thermal result recorded in §3.7.10 item 5 (Allen); service / ORU swap access through the closed nose: UNKNOWN.

**5. Allen's thermal check: closed factory nose cone and internal payload-bay compressors (27 Dec 2026).**

Results as returned by Allen and relayed for this draft. Labels are kept as given.

**5.1 Forward-dome heat leak** (forward dome `80–87.8 m²`, 30-layer MLI, DERIVED):

| Nose-cone case | Wall temperature | Forward-dome heat leak | Verdict |
|---|---|---|---|
| Closed factory nose cone **with** inorganic white exterior coating (`α_s = 0.15`, `ε = 0.91`) | `T_wall ≈ 227 K` | **`82–90 W`** | **PASSES** |
| Bare `304L` nose cone | `324–350 K` | **`391–534 W`** (`4.5–6.1×` higher) | **FAILS** |

- The coated closed nose cone is essentially identical to the open / jettisoned nose cone, and it shields the forward-dome MLI from LEO atomic oxygen, UV and micrometeoroid / orbital debris (MMOD) without an exposed woven-glass outer cover.
- **Mandatory:** inorganic white coating on the nose cone and payload bay.
- Ratio check (DERIVED arithmetic): `391 / 90 = 4.3×` to `534 / 82 = 6.5×` across the range ends; like-for-like ends give `391 / 82 = 4.8×` and `534 / 90 = 5.9×`. The stated `4.5–6.1×` sits inside that span; the underlying pairing is not stated here.

**5.2 Closed `8.0 m` payload bay with 3 active `1 kW` compressors** (`16–19 kWe` input; stray casing / inverter heat `5–8 %` = `0.8–1.5 kW`, ASSUMED):

| Bay case | Result | Verdict |
|---|---|---|
| Passive bare `304L` bay | Electronics `+144 to +189 °C` | **HARD FAILS** |
| Liquid cold plates on all 5 compressor drives / inverters tied into the warm reject loop + white exterior bay / nose + high-`ε` (`≥ 0.80`) interior | Stray casing temperature `+17 to +50 °C` (DERIVED) | **PASSES** |

**5.3 Exterior `4.60 m` (`130.1 m²`) radiator band capacity** (`20.69 kW` with backing leak):

| Compressor input | Heat rejection | Against `20.69 kW` capacity | Verdict |
|---|---|---|---|
| `16.0–17.5 kWe` | `19.0–20.5 kW` | within capacity | **PASSES** |
| `19.0 kWe` | `22.0 kW` | short by `1.3 kW`; needs `+0.30 m` axial, `4.89 m` / `138.4 m²` | **SHORT** |

- The exact `1 kW` `90 K` reverse-turbo-Brayton specific input (`W/W`) remains **UNKNOWN** (§3.7.6 item 12). Until it is known, whether the band must grow to `4.89 m` / `138.4 m²` is **UNKNOWN**.
- Check (DERIVED arithmetic): `22.0 − 20.69 = 1.31 kW`, consistent with "short by `1.3 kW`".

**5.4 Four mandatory items to book.** Extra mass of each is **UNKNOWN** until sized. The nose / bay white-coating mass is partly offset by removing the exposed forward-dome woven-glass outer cover (offset not sized; §3.7.9 booked the forward + aft dome cover together at `+0.034–0.057 t`, and the forward / aft split of that figure is not stated).

| # | Mandatory item | Mass |
|---|---|---|
| a | Inorganic white exterior coating on the closed payload bay and the factory nose cone | UNKNOWN |
| b | Liquid cold plates on all 5 compressor inverters / controllers | UNKNOWN |
| c | Dual redundant warm reject-loop hull feedthroughs through the unpressurised bay wall above the forward dome, plus vacuum-jacketed / G10-isolated cryogenic cold-side penetrations through the forward-dome MLI | UNKNOWN |
| d | Continuous LEO vacuum venting of the closed bay (`< 10⁻² Pa`, so the forward-dome MLI does not short-circuit by gas conduction) | UNKNOWN |

**6. Hard internal packaging constraint: inward-upward Pez-door swing-arc / retract keep-out volume (Craig Hoenderop constraint, relayed 27 Dec 2026, 2:50 PM AEDT).**

- **Constraint.** The Starship Pez payload door pivots / retracts **up and inwards into the 8.0 m payload bay**, which takes up internal keep-out volume. This is a **hard internal packaging constraint** for the two solar-array rolls, the twin C-arm mechanism, and the five 3 + 2 × 1 kW compressors stowed on the forward bulkhead deck. None of these items, and none of their deployment paths (letterbox exit, 90° rotation, C-arm extension and swing), may occupy the door's swing-arc / retract volume.
- **Photo inspection (26 Dec 2026 Pez reference photos, `/workspace/records/flight-references/`):**

| Photo | What is visible | Door hinge / retract geometry |
|---|---|---|
| `ref_Starship_PEZ_payload_door_open_JohnCargile_20261226.jpg` | Exterior view, Pez slot open; dark bay interior with faint vertical internal features | Door panel, hinges and retract path **not visible** |
| `ref_Starship_PEZ_door_slot_upgraded_StarshipGazer_20261226.jpg` | Exterior view, Pez door closed; rounded-end door outline and surrounding doubler on the hull | Internal mechanism **not visible** |
| `ref_Starship_PEZ_Flight11_onorbit_payload_deploy_SpaceX_20261226.jpg` | Interior bay view with dispenser rails and wall-mounted mechanisms | Door panel, hinges and retract path **not identifiable** |
| `ref_Starship_PEZ_S31_dispenser_KevinRandolph_20261226.jpg`, `ref_Starship_PEZ_upgraded_dispenser_StarshipGazer_20261226.jpg` | Pez dispenser hardware on the ground | Door mechanism **not shown** |

- **Geometry status:** exact internal hinge location, pivot axis, door-panel travel, retract path and keep-out volume dimensions: **UNKNOWN** (not directly visible in the photos). The inward-upward motion is recorded as Craig Hoenderop's constraint, not as a photo measurement.
- **To verify before packaging is fixed:** door swing-arc / retract envelope inside the bay; clearance from that envelope to the stowed rolls, C-arms, lead-screw actuator and compressors; whether the door must be fully retracted before the rolls start the letterbox exit; and whether the retracted door narrows the slot opening available to the rolls and canister (all UNKNOWN).

7. **Deployment drive lock — Option B2 onboard `GCH₄` ullage tap pneumatic (27 Dec 2026, 8:02 PM AEDT, LOCKED by Craig Hoenderop).**
   - **Selected baseline:** **Option B2 — onboard `GCH₄` ullage tap pneumatic deployment drive** (source: `Ship_Station_Rev1.5_Pneumatic_vs_LeadScrew_Deployment_Study_27Dec2026.md`, §9 / §9.8). Supersedes the provisional electric lead-screw actuator reference in item 4 above (earlier text kept as the record).
   - **Locked figures (ASSUMED/DERIVED):** total drive mass **`~5.1–12.4 kg`**; gas draw **`~7.8–24.0 g` `GCH₄`** at `0.5 MPa` (`~127–139 K` saturation; `~3.4 kJ` warming to `~200 K` along the sun-exposed leeward pipe run during sunlit deployment); open Pez-slot pump-down (`~6.2 m²` slot, `~690–890 m³/s`) drops bay pressure below `10⁻² Pa` in **`~1–4 s`** even on an instant dump; redundant post-lock shutoff closed after dual `180°` mechanical collar pins click home.
   - **Discarded alternative:** Electric lead screw + slip clutch + dual pins (`~10–21 kg`, ASSUMED/DERIVED) — rejected on mass in favour of Option B2 pneumatic.
   - **Visual / geometry status:** Superseded by item 8 below (Pez-door twin C-bracket mechanism dumped).

8. **LOCKED DESIGN REVERSAL — Two-door Port/Starboard straight-out linear deployment (27 Dec 2026, 8:11 PM AEDT, LOCKED by Craig Hoenderop).**
   - **Locked baseline (updated 8:20 PM AEDT — DRIVE REVERSAL):** The **8.0 m payload bay is a solid, integral structural part of the ship** (continuous structural hull wall — not a separate Pez dispenser module) with **two opposed port-and-starboard openings** cut directly into the bay walls. **Electric linear actuators** (port and starboard — **NO pneumatic drive**, superseding item 7 Option B2) ram the stowed solar rolls **straight out linearly** (180° opposed) through thin **frangible membranes** (HDPE, polypropylene, or ABS under active thermal/structural/rupture study by Allen & Tsiolkovsky — zero hinges, zero door actuators, zero door seals).
   - **Eliminated hardware & mechanisms (updated 8:12 PM AEDT):** **PEZ dispenser door removed entirely from Ship Station Rev 1.5** (zero Pez door on the hull, zero Pez retract keep-out volume, **no pivot, no swing arc, no C-bracket**). Deployment is strictly **two opposed port-and-starboard doors only** with straight-out linear pneumatic deployment. Earlier Pez-door and C-arm text in items 1–6 above is kept as the historical record and is **SUPERSEDED / DUMPED**.
   - **Engineering & visual sequencing:** Prove the **two-door + straight-out linear push principle first** (Bonestell deterministic Blender `bpy` principle study dispatched 8:11 PM AEDT, `/workspace/renders/ship-station/06_ship_station_linear_twodoor_principle.png`), then size and integrate the solar panels/blankets second.
   - **Unchanged architecture:** Factory intact nose cone, zero tiles, zero aero flaps, white-coated `0.40 mm` beaded `316H` twin skin + G10 M6 standoffs + 30-layer MLI, and internal payload-bay stowage of the five `3 + 2 × 1 kW` compressors on the forward bulkhead deck remain in place (open door-structure / bay-layout sizing for the dual port/starboard doors is UNKNOWN until sized).

**Mass status.** The §3.7.9 totals, **7.697 t nominal / 8.392 t conservative**, are not yet re-summed in this subsection because the remaining §3.7.10 hardware is unsized. Booked for the deployment drive under item 7: **`~5.1–12.4 kg`** (Option B2 `GCH₄` pneumatic, ASSUMED/DERIVED). Still not yet booked: the twin C-bracket, centre joint and rotary-drive masses (item 4.4), and Allen's four mandatory items (item 5.4 a–d), all UNKNOWN until sized. If the radiator band must grow to `4.89 m` / `138.4 m²` (item 5.3), its mass also changes; not sized here.


#### 3.7.11 Hinged 304L porthole cover, flat end bulkhead, under-bedplate drive, and Option 1 aft-end 90° gate-swing solar canister (28 Dec 2026 locked baseline)

**Status: Published Rev 1.5 (28 Dec 2026).** Locked baseline of 28 Dec 2026 (consolidated 12:04 PM AEDT, after review of the redrawn Image 3). Source study: `calcs/Ship_Station_Rev1.5_Hinged_304L_Door_And_Sealing_Collar_28Dec2026.md` and its locked addenda (10:49 AM, 10:54 AM, 11:28 AM and 11:46 AM AEDT). Decision-log items 9–18 at the end of this paper record the intermediate 27–28 Dec 2026 steps (PTFE covers, V-blade, spanning pusher, pop-off cover, nose ball) and are kept as history; this subsection is the current baseline and supersedes them where they differ.

**Supersession note for §3.7.10 item 8.** Item 8 (27 Dec 2026, 8:20 PM AEDT) carried thin frangible polymer membranes over the two opposed openings. That cover is **SUPERSEDED BY §3.7.11**: each opening is now a `Ø0.850 m` circular bore closed on ascent by a flush hinged `2.0 mm` `304L` porthole cover. The two-opposed-port/starboard straight-out linear deployment principle of item 8 is kept. Item 8 text stays as the record.

**Coordinate convention (used in all views).** `+Z` = forward / nose-ward / Sun-ward; `−Z` = aft / engine-end; `Z = 0` = `Ø0.850 m` bore centre (rim at `±425 mm`); `±Y` = port / starboard (radial outward); `+X` = windward / heat-shield belly; `−X` = leeward docking side; `r = 4.500 m` = hull outer mould line.

**1. Bay and porthole bore (LOCKED).**

| Item | Value | Label |
|---|---|---|
| Payload bay | Solid integral `8.0 m` ID / `9.0 m` OD `304L` bay (continuous structural hull wall) | 8.0 m bay PUBLISHED (§3.7.10); wall ASSUMED |
| Bores | Two opposed port (`−Y`) and starboard (`+Y`) `Ø0.850 m` circular bores, `0.567 m²` each | DERIVED area |
| Ascent cover | Flush `2.0 mm` `304L` round cover, `Ø0.844 m`, `3.0 mm` seam, `0 mm` external protrusion on ascent | DERIVED geometry |
| Cover stiffening | `6` inner radial stiffener ribs | DERIVED check: unstiffened `2.0 mm` cover FAILS Mach 1.1 flutter (span `844 mm` > `592 mm` allowable); with 6 ribs sector arc `442 mm` < `592 mm`, PASS; 4 ribs FAIL / marginal |
| Cover skin mass | `8.95 kg` per side, `17.90 kg` both sides; ribs `2.24 kg` per side (`25%` of skin) | DERIVED; rib fraction ASSUMED |

**2. Single locked hinge orientation — BOTTOM / AFT (`−Z`) (LOCKED, identical on port and starboard, all views).**

- **Hinge:** continuous recessed 4-bar lifting goose-neck at **BOTTOM / AFT (`−Z`, `Z = −425 mm`)**, `0 mm` ascent protrusion, **`23.0 mm` hull clearance at `120°`**. Recessed pocket in the hull ring frame `r = 4.44–4.500 m`, `Z = −435` to `−505 mm`. Hinge clearance stays positive from `+204 °C` to `−130 °C` (cold clearance loss `0.006–0.009 mm` vs `0.08–0.15 mm` nominal, DERIVED; PASS, no binding).
- **Hold-open:** cover locked permanently open at `120°` by a passive one-way tangential `86°` nitrided `17-4PH` ratchet pawl + `C63000` sector + `120°` hard stop.
- **Snap-lock:** captive frangible double-shear snap-lock `180°` opposite the hinge, at **TOP / FORWARD (`+Z`, `Z = +425 mm`)**. Purely load-triggered (no pressure, pyrotechnic or separate command trigger). Both halves stay captive after the snap: **zero FOD**.
- **Why aft (`−Z`) and not forward (`+Z`):** at `120°` open the cover swings outboard (`r = 4.50 → 5.24 m`) and aft (`Z = −425 → −850 mm`), fully outside the hull outer mould line, clear of the inboard rail bedplate and under-bedplate motor, and fully aft of the Nose-to-Sun (`+Z`) solar wing (`0%` cell shadowing). A top / forward hinge would park the open cover Sun-ward of the wing root and cast a permanent shadow, so it is REJECTED.

**3. Flat end bulkhead and contact roller — hemispherical nose dome DELETED (LOCKED, 11:27–11:28 AM AEDT).**

- The hemispherical domed nose cap (`R = 0.360 m`, `2.0 mm` `304L`, `~13.0 kg/side`, ASSUMED) is **deleted**.
- It is replaced by a **plain flat end bulkhead** carrying the outboard drum bearing, plus a **small `Ø60 mm` low-friction contact roller** (`60 mm` proud, `~2.0 kg/side` including local doubler, ASSUMED) at **TOP / FORWARD (`+Z`, `Z = +325 mm`)**, `0.750 m` from the `Z = −425 mm` hinge.
- Savings: **`−0.30 m`** canister length, **`−11.0 kg/side`**, **`−22.0 kg` total** (`US$19,800` delivered launch cost at `US$900,000/t`) (DERIVED / ASSUMED).
- **Why the roller is outboard of centre:** a centre push needs twice the pin force at the actuator, and the cold snap then needs about `25–27 kN`, at or above the `25 kN` rating (factor `0.91–0.98`) — **centre push FAILS**. At `0.750 m` from the hinge the lever ratio is `1.13`; the actuator needs about `14.3–15.4 kN`, factor `1.62–1.74` on `25 kN` (DERIVED). This holds only for a hold factor of `1.5`; at hold factor `2.0` the factor falls to `1.22–1.31` — **FAIL**.

**4. Linear drive and rail bed (LOCKED).**

- **Lead screw:** single fixed-length rotating `3.90 m` `Tr48×8` lead screw per side, between the rails. A telescopic lead screw was rejected (buckling, stiffness, complexity).
- **Rails:** dual `4.05 m` `25 mm` profiled rails at `±275 mm`, with `4` flanged `Si₃N₄` ceramic-hybrid carriages on the `0.80 m` tail-sled. Rail 1 fixed master, Rail 2 laterally floating, to absorb the `+204 °C` to `−130 °C` thermal swing. Dry `MoS₂` / `WS₂` lubrication, no wet grease.
- **Nut:** traveling `C63000` bronze nut.
- **Motor:** plain metallic dual-winding BLDC + `50:1` gearbox tucked **under the bedplate (`Z = −555 mm`)**, driving the screw through a `1:1` spur pair. **Zero `Z = 0` pushrod.**
- **Bore interface:** thin white `Ø0.820 m` `304L` flush aft flange at `r = 4.500 m`, `15 mm` radial gap inside the `Ø0.850 m` bore; **zero labyrinth**, non-plugging (`4–6 kg` total both sides, DERIVED / ASSUMED).

**5. Option 1 aft-end `90°` gate swing (LOCKED, 11:46 AM AEDT).** Replaces the midpoint pivot, which was rejected after a `1.10 m` physical hull clash was caught on Image 3.

- **Pivot:** the `3.20 m` `Ø0.720 m` C-cradle hinges at its aft centreline **`(X = 0, |Y| = 5.000 m, Z = 0)`** on a `0.50 m` gusseted stub mast outboard of the `Ø0.820 m` flush aft flange, on a `Ø35 mm` `17-4PH` dual-shear clevis. The hinge pin must sit on the aft centreline (`X = 0`): a `+X` corner pivot (`X = +0.36 m`) would swing the leeward corner to `|Y| = 4.280 m`, `220 mm` into the hull.
- **Clearances:** minimum hull clearance across `0° → 90°` is **`140.0 mm`** (at `90°`, `|Y|_min = 4.640 m`). The `120°`-open aft cover sits at `Z = −425` to `−850 mm` against the C-cradle bottom at `Z = −330 mm`, giving **`≥ 95 mm`** axial clearance throughout the swing.
- **Swing direction:** both port and starboard drums swing `90°` toward **`+X` windward**, from `X = 0` to `X = +3.20 m` (centre `X = +1.60 m`). The **`−X` leeward docking corridor (`X < 0`) stays `100%` clear**, with symmetric port / starboard balance (`< 0.6 mm` wet CG shift).
- **Rollout:** the `3.1 × 19.4 m` solar blanket unrolls **radially straight outward** (`X = +0.05` to `+3.15 m`, `|Y| = 5.36 → 24.76 m`), cells facing **`+Z`** (Nose-to-Sun attitude, fixed zero-gimbal wings; locked 10:54 AM AEDT).
- **Drive and lock:** twin `UNS N07718` torsion springs (`80 N·m` nominal, `100 → 60 N·m`) + passive eddy-current damper (`ω_max = 0.08 rad/s` = `4.6°/s`, `~19.6 s` controlled `90°` swing, ASSUMED) + dual-pawl ratchet. End-pivot inertia `I_end = 1,240.5 kg·m²` (`360 kg`, `L = 3.20 m`, `4×` the midpoint inertia, DERIVED); latch-stop kinetic energy `3.97 J`, stop torque `397 N·m`, pawl shear `3.31 kN` at `120 mm` radius (`SF > 5` on the nitrided `17-4PH` dual-pawl ratchet / `C63000` sector, DERIVED).
- **Deployed cantilever load:** `113 N·m` at `0.02 g` RCS / reboost; `565 N·m` at `0.10 g` contingency docking bump (DERIVED) — PASS on the clevis and stub mast.
- **Mass:** **`+6 to +9 kg/side` (`+12 to +18 kg` total)** against the rejected midpoint pivot (`US$10,800–16,200` delivered), but still **`−4 to −10 kg` net lighter** once the `−22.0 kg` dome deletion is counted (ASSUMED / DERIVED).

**6. Deployment sequence.**

1. Ascent: both `Ø0.844 m` covers sit flush in their bores, held by the captive snap-lock at `+Z`.
2. On orbit: the fixed `3.90 m` screw rotates; the traveling nut drives the canister straight outboard. The `Ø60 mm` roller at `Z = +325 mm` pushes the cover; the snap-lock breaks and both halves stay captive.
3. The cover swings outward on the aft (`−Z`) goose-neck and locks open at `120°`.
4. The canister runs fully outboard; the `4` carriages and nut stay inside the hull on the tail-sled; the flat end bulkhead and aft flange sit at the bore.
5. The C-cradle swings `90°` toward `+X` windward on its aft-end pivot (`~19.6 s`) and latches on the dual-pawl ratchet.
6. The `3.1 × 19.4 m` blanket unrolls radially outward (`±Y`), cells facing `+Z`.

**7. Open items for §3.7.11 (none decided here).**

1. **OPEN — ascent pin-load reconciliation:** Allen's `3.26 kN` ascent pin load against Tsiolkovsky's `6.45 kN` ascent pin load. On the `6.45 kN` basis, Allen's `C63000` `3.12 mm` pin (hot hold `5.50 kN`) has a factor of only `0.85`. The snap-lock size cannot be closed until this is reconciled.
2. **OPEN — bay venting:** the `3.0 mm` seam gives `79.8 cm²` per side, `159.7 cm²` both sides, which can vent only about `66 m³`; a bay of about `402 m³` would need about `980 cm²` on the steepest Flight 13 pressure drop (DERIVED). Bay free volume and other vents: UNKNOWN. If the bay does not vent, internal pressure can load the cover far above `11.4 kN`.
3. Hold factor `1.5` vs `2.0` for the snap-lock: `2.0` does not fit inside the `25 kN` rating.
4. Snap-lock alloy strengths at `+204 °C` and `−130 °C`: ASSUMED typical values, to be confirmed by test; cold snap test of the captive pocket still to be done.
5. Carriage load share under the deployment moment: UNKNOWN.
6. §3.7.9 / §3.7.10 mass totals are **not re-summed** for this subsection.

---

## 4. Bare Ship baseline (Rev 1.4)

The bare Ship baseline is the same Starship Block 2 Ship (Ship 33 class) depot with no MLI. It shows why insulation is needed before the depot can be filled. Source: MLI-Boiloff-Study file 04, the never-fills comparison, Ship Station rows (Rev 1.8, 14 Dec 2026; Rev 1.9, 26 Dec 2026, which changed only Booster Station dollar columns). Tanker delivery 100 t per flight: ASSUMED (§1.3). Load 1,500 t: PUBLISHED (secondary report), Block 2.

Label: boil-off rates, break-even cadences and ratios DERIVED (file 04); verdicts as stated in file 04.

| Configuration | Boil-off rate | Break-even 100 t cadence | Boil-off / inflow at 6-day cadence (16.67 t/day) | Boil-off / inflow at 12-day | Boil-off / inflow at 24-day | Verdict at realistic cadence |
|---|---|---|---|---|---|---|
| **Bare polished 304 Ship, no MLI** (Nov 2026 paper, 88 kW) | **26.7 t/day** (32,957 L/day; 20.3 t LOX + 6.4 t LCH4) | Every **3.75 d** | **1.60×** | 3.20× | 6.41× | **NEVER FILLS** |
| **Bare Ship, Coracle central / aged 304, no MLI** (130 kW) | **39.0 t/day** (2.4 %/day; empty in 34–41 d) | Every **2.56 d** | **2.34×** | 4.68× | 9.36× | **NEVER FILLS** |
| Foam-only / SOFI (5 cm + white), for contrast | 7.1 t/day | Every 14.1 d | 0.43× | 0.85× | 1.70× | Marginal; never fills at 24 d |
| **30-layer MLI, Ship Station (950 m², current baseline; §3.3)** | **0.60 t/day** (723.0 L/day) | Every **166.7 d** | **0.036×** | 0.072× | 0.144× | **Fills cleanly** |

- At the 6-day cadence (PUBLISHED (secondary report), §1.3), a bare Ship loses more in each 6-day interval than one 100 t tanker delivers: 160 t per 6 days at 26.7 t/day and 234 t per 6 days at 39.0 t/day (DERIVED, file 04). The tank never fills.
- MLI cuts the Ship's passive loss from 26.7–39.0 t/day bare to 0.60 t/day (DERIVED). The primary working baseline, MLI + active cryocoolers (§3.4), is sized to cancel that remaining 0.60 t/day.
- Bare-Ship heat loads (88 kW and 130 kW) are the file 04 source values; no bare-Ship figure is recomputed in this paper.

---

## 5. Fill counts (Rev 1.4)

Fill counts are the tanker visits needed to fill one Ship Station depot to 1,500 t (PUBLISHED (secondary report), Block 2) and leave it full. Tanker delivery 100 t per visit: ASSUMED. Boil-off accrues across the N − 1 intervals between visit 1 and visit N (file 04 §3 method). Source: MLI-Boiloff-Study file 04 §3, Ship depot rows. The visit counts were recomputed for Rev 1.4 with that method and match file 04.

- **No-boil-off count:** 1,500 t ÷ 100 t = **15 tanker visits** (DERIVED). The §6.1 price tables use 15, 16 and 17 tanker launches; 16 and 17 are delivered-price cases, not a separate fill schedule.

Label: every figure in this table DERIVED (100 t per visit ASSUMED).

| Case | 6-day cadence (NASA target, PUBLISHED (secondary report)) | 2-day cadence (ASSUMED aggressive case) |
|---|---|---|
| **With MLI (0.60 t/day, Ship Station passive reference)** | **16 visits** · 90 d · 54.0 t boiled off | **16 visits** · 30 d · 18.0 t boiled off |
| Bare 304, no MLI (26.7 t/day) | **NEVER FILLS** (loses 160 t / 6 d) | 32 visits · 62 d · 1,655.4 t boiled off |
| Bare Coracle / aged 304, no MLI (39.0 t/day) | **NEVER FILLS** (loses 234 t / 6 d) | 65 visits · 128 d · 4,992 t boiled off |

- With MLI, boil-off adds one tanker visit over the no-boil-off count of 15, at both cadences (DERIVED).
- With MLI + active cryocoolers (primary working baseline), boil-off is targeted as close to zero as practicable, so the fill count tends toward the 15-visit no-boil-off count; the achieved residual boil-off is UNKNOWN, so no separate active-cooling visit count is booked.
- Fill duration depends on cadence: 15–17 tanker launches take about 1.8–2.1 days per tanker to fit inside 31 days, and 15–17 weeks at 1 tanker per week (§3.5 fill-timing note). Demonstrated Starship tanker cadence: UNKNOWN.
- Propellant drawn off by departing Ships during or after the fill is not included; the transfer method is UNKNOWN (§7).
- No fill schedule is locked.

---

### 5.1 Rev 1.5 fill counts on the Block 3 / V3 load (26 Dec 2026)

Fill counts are the tanker visits needed to fill one Ship Station — Orbital Depot to **1,600 t** (Block 3 / V3) and leave it full. Tanker delivery 100 t per visit: ASSUMED (§1.3). Same method as Rev 1.4 §5 (file 04 §3): boil-off accrues across the N − 1 intervals between visit 1 and visit N. Recomputed in Python for Rev 1.5; the same script reproduces the Rev 1.4 Block 2 counts (15 zero-boil-off; 16 passive at both cadences).

- **Zero-boil-off count:** 1,600 t ÷ 100 t = **16 tanker visits** (DERIVED).

Label: every figure in this table DERIVED (100 t per visit ASSUMED; 0.60 t/day passive MLI rate DERIVED, carried from Rev 1.4 §3.3).

| Case | 6-day cadence (NASA target, PUBLISHED (secondary report)) | 2-day cadence (ASSUMED aggressive case) |
|---|---|---|
| **Zero boil-off (MLI + active cryocoolers, target)** | **16 visits** | **16 visits** |
| **With passive MLI (0.60 t/day, Ship Station passive reference)** | **17 visits** · 96 d · 57.6 t boiled off · net 1,642.4 t | **17 visits** · 32 d · 19.2 t boiled off · net 1,680.8 t |
| Rev 1.4 Block 2, passive MLI (history) | 16 visits · 90 d · 54.0 t | 16 visits · 30 d · 18.0 t |

- Check, 16 visits with passive MLI at 6 days: 1,600 − 0.60 × 15 × 6 = 1,600 − 54.0 = 1,546.0 t, short of 1,600 t, so 16 visits do not fill it. At 17 visits: 1,700 − 57.6 = 1,642.4 t (DERIVED).
- Check, 16 visits with passive MLI at 2 days: 1,600 − 0.60 × 15 × 2 = 1,582.0 t, short of 1,600 t. At 17 visits: 1,700 − 19.2 = 1,680.8 t (DERIVED).
- With MLI + active cryocoolers, the fill count tends toward the 16-visit zero-boil-off count; the achieved residual boil-off is UNKNOWN, so no separate active-cooling visit count is booked.
- **Active cryocooler fill cadence against the 31-day demonstrated floor:** 16 visits (zero boil-off) to 17 visits (passive MLI) inside 31 days needs a tanker every **1.94 to 1.82 days** (31 ÷ 16 = 1.9375 d; 31 ÷ 17 = 1.8235 d) (DERIVED). At 1 tanker per week the fill alone takes **16–17 weeks**. Demonstrated Starship tanker cadence: UNKNOWN.
- Passive boil-off 0.60 t/day is **0.0375 %/day of 1,600 t** (DERIVED). The 0.60 t/day rate comes from the 1.95 kW heat leak on the 950 m² MLI (§3.2–§3.3), not from the load. Whether the Block 3 hull changes the 950 m² MLI area is not studied: UNKNOWN.
- Propellant drawn off by departing or visiting Ships during or after the fill is not included (§7).
- No fill schedule is locked.

## 6. Cost

### 6.1 Ship Station: delivered orbital propellant price and arriving-ship refill cost (Rev 0.8)

**Framing.** This section is framed around **mission essentials**: what it takes to depart LEO for the Moon or Mars. It is not framed around affordability.

**Motive — "orbit fuel" and the push toward zero loss (Craig Hoenderop, 22 Dec 2026).** Once lifted to low Earth orbit, propellant is no longer Earth fuel — it is **orbit fuel**, a different commodity whose cost is dominated by the delivery flights to LEO. Investigating the estimated delivered price per litre of orbit fuel (US$746.93–$846.52/L blended, US$1,026.90–$1,163.82/L LOX, US$379.80–$430.44/L LCH4 at US$90.0M/launch across 15–17 tankers; `DERIVED`) shows that even low passive MLI boil-off vents away hundreds of thousands of dollars of orbit fuel every day: **US$540,000/day** (US$197.1M/year) at Ship Station's 0.60 t/day passive rate, (DERIVED, 15-tanker US$90.0M/launch delivered basis of US$900,000/t). On the basis published in Booster Station Rev 1.6 (26 Dec 2026), where the station's own launch is amortised once over its load, Booster Station Option A passive boil-off on 3,650 t at 0.89 t/day is **$10,973/day** (Scenario A, $45M/hit), **$21,945/day** (Scenario B, $90M/hit) and **$878/day** (Scenario C, $3.6M/hit) (DERIVED); Ship Station on that same basis is $18,000/day, $36,000/day and $1,440/day (DERIVED; Headline). *History, not current:* Rev 1.3 compared against roughly US$828,000/day (US$302.2M/year) for Booster Station Option A on the 1 Dec 2026 basis of 0.92 t/day, valued at the delivered US$900,000/t; the same delivered-basis valuation of the current 0.89 t/day is US$801,000/day. Neither is the published Booster Station Rev 1.6 boil-off cost. That finding is what triggered the push toward **zero-loss** orbital propellant storage: venting hundreds of thousands of dollars per day of delivered orbit fuel into space (Ship Station US$540,000/day on the delivered basis above) justifies additional capital and engineering effort to eliminate the loss, including revisiting active **cryocoolers** on orbit (previously excluded from the passive Option A baseline). **Baseline direction update (Craig Hoenderop, 22 Dec 2026, 11:31 AM AEDT — working baseline, not locked):** MLI + active cryocooling (zero-loss orbit fuel) is now elevated to the primary target above passive boil-off-tolerant storage for both Ship Station and Booster Station; the previously shelved cryocooler design track is reactivated for close-out.

**Launch-cost basis.**
- **US$90.0M per launch**: PUBLISHED, a commercial space-station operator's FY2025 SEC 10-K, 10 Mar 2026, single-cycle, zero reuse credit. This is the basis Craig Hoenderop set on 22 Dec 2026 ("So it's 90 million. Run on those numbers.").
- **US$45.0M per launch**: ASSUMED, 2-cycle reuse. Shown alongside for reference only.
- All figures are in **USD**.

**Full Ship Station load:** 1,500 t / 1,807,407 L (1,025,416 L LOX at 78% mass share + 781,991 L LCH4 at 22% mass share). DERIVED, Ship Station Paper Rev 0.7. Starship runs LOX and liquid methane (LCH4), not hydrogen.

**Delivered orbital propellant price, 15 to 17 tanker launches to fill one Ship Station.** DERIVED: total launch cost ÷ litres. Component prices allocate the total by mass share (78% LOX, 22% LCH4) and divide by that component's litres.

| Tanker launches, at US$90.0M/launch (PUBLISHED) | Total fill cost | Blended | LOX (78% mass) | LCH4 (22% mass) | Label |
|---|---|---|---|---|---|
| 15 launches | $1.350B | **$746.93/L** (74,693 ¢/L) | **$1,026.90/L** (102,690 ¢/L) | **$379.80/L** (37,980 ¢/L) | DERIVED |
| 16 launches | $1.440B | **$796.72/L** (79,672 ¢/L) | **$1,095.36/L** (109,536 ¢/L) | **$405.12/L** (40,512 ¢/L) | DERIVED |
| 17 launches | $1.530B | **$846.52/L** (84,652 ¢/L) | **$1,163.82/L** (116,382 ¢/L) | **$430.44/L** (43,044 ¢/L) | DERIVED |

At US$45.0M/launch (ASSUMED), every figure halves:

| Tanker launches, at US$45.0M/launch (ASSUMED) | Total fill cost | Blended | LOX (78% mass) | LCH4 (22% mass) | Label |
|---|---|---|---|---|---|
| 15 launches | $675.0M | $373.46/L (37,346 ¢/L) | $513.45/L (51,345 ¢/L) | $189.90/L (18,990 ¢/L) | DERIVED from ASSUMED launch cost |
| 16 launches | $720.0M | $398.36/L (39,836 ¢/L) | $547.68/L (54,768 ¢/L) | $202.56/L (20,256 ¢/L) | DERIVED from ASSUMED launch cost |
| 17 launches | $765.0M | $423.26/L (42,326 ¢/L) | $581.91/L (58,191 ¢/L) | $215.22/L (21,522 ¢/L) | DERIVED from ASSUMED launch cost |

At US$3.6M/launch (Scenario C, ASSUMED 25-cycle hardware-only amortisation scaled on reference medium-lift vehicle's 25-flight accounting life; refurbishment and launch operations excluded):

| Tanker launches, at US$3.6M/launch (Scenario C, ASSUMED) | Total fill cost | Blended | LOX (78% mass) | LCH4 (22% mass) | Passive boil-off (0.60 t/day) | Label |
|---|---|---|---|---|---|---|
| 15 launches | $54.0M | $29.88/L (2,988 ¢/L) | $41.08/L (4,108 ¢/L) | $15.19/L (1,519 ¢/L) | $21,600/day ($7.884M/year) | DERIVED from ASSUMED launch cost |
| 16 launches | $57.6M | $31.87/L (3,187 ¢/L) | $43.81/L (4,381 ¢/L) | $16.20/L (1,620 ¢/L) | $23,040/day ($8.410M/year) | DERIVED from ASSUMED launch cost |
| 17 launches | $61.2M | $33.86/L (3,386 ¢/L) | $46.55/L (4,655 ¢/L) | $17.22/L (1,722 ¢/L) | $24,480/day ($8.935M/year) | DERIVED from ASSUMED launch cost |

**One litre of each, at the pump in orbit (15 launches).** At US$90.0M/launch: LOX $1,026.90 + LCH4 $379.80 = **$1,406.70**. At US$45.0M/launch: LOX $513.45 + LCH4 $189.90 = **$703.35**. DERIVED.

**Basis note (DERIVED prices).** These delivered prices charge the tanker launches that fill the station. They are a different basis from the headline boil-off prices of $24.90/L (Scenario A), $49.80/L (Scenario B), and $1.99/L (Scenario C), which amortise the station's own pad load and launch once over 1,807,407 L. The two are not interchangeable.

**Total fuel value to refill one arriving Ship at Ship Station.** DERIVED from ASSUMED refill fractions.

- **Residual fuel on arrival: UNKNOWN.** SpaceX has not published it. Reaching LEO consumes nearly all ascent propellant, leaving only header reserves and residuals, so a real top-up is typically more than 7/8 of a tank, closer to about 95% or more. Craig Hoenderop's estimates on 22 Dec 2026 were 7/8 and 6/8 of a tank.

| Refill case | Propellant | Litres | At US$90.0M/launch, 15–17 tankers | At US$45.0M/launch, 15–17 tankers (ASSUMED) | Label |
|---|---|---|---|---|---|
| Full tank, 100% | 1,500.0 t | 1,807,407 L | **$1.350B–$1.530B** | $675.0M–$765.0M | DERIVED |
| 95% top-up (ASSUMED) | 1,425.0 t | 1,717,037 L | **$1.283B–$1.454B** | $641.2M–$726.8M | DERIVED |
| 7/8 tank, 87.5% (ASSUMED) | 1,312.5 t | 1,581,481 L | **$1.181B–$1.339B** | $590.6M–$669.4M | DERIVED |
| 6/8 tank, 75.0% (ASSUMED) | 1,125.0 t | 1,355,555 L | **$1.013B–$1.148B** | $506.3M–$573.8M | DERIVED |

*Rounding note (Rev 0.8, DERIVED):* the 6/8 row at US$90.0M is exactly $1.0125B–$1.1475B, shown above as the notes' $1.013B–$1.148B. The 95% row at 15 launches and US$90.0M is exactly $1.2825B, shown as $1.283B.

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

### 6.2 Ship Station: orbit-fuel payback of MLI + active cryocoolers (Rev 0.9)

US$90.0M per launch (PUBLISHED, a commercial space-station operator's FY2025 SEC 10-K). Value per tonne delivered: $900,000 (15 tankers), $960,000 (16), $1,020,000 (17) (DERIVED).

| Item | 15 tankers | 16 tankers | 17 tankers | Label |
|---|---|---|---|---|
| Passive loss at 0.60 t/day | $540,000/day | $576,000/day | $612,000/day | DERIVED |
| Value of central ZBO mass 2.857 t (= dollar payback at 4.76 days) | $2,571,289 | $2,742,708 | $2,914,127 | DERIVED |
| 5-year propellant kept, 1,095.0 t | $985.5M | $1,051.2M | $1,116.9M | DERIVED |

Dollar payback period equals mass payback period (4.76 days) because the daily dollar rate is daily mass × a fixed $/t. ZBO hardware purchase cost: UNKNOWN, not included. The headline Scenario A / B boil-off prices ($24.90/L, $49.80/L) are a different basis (station's own launch amortised once) and are kept for reference only.

### 6.3 Ship Station: 6-month orbit-fuel savings and payback (Rev 1.0, working baseline, not locked)

Source: Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md §7. Window 180 days.

| Item | Value | Label |
|---|---|---|
| Passive boil-off avoided, 0.60 t/day × 180 days | **108.0 t** | DERIVED |
| Orbit-fuel value at US$900,000/t (15 tankers) | **US$97.20M** | DERIVED |
| At US$960,000/t (16 tankers) | US$103.68M | DERIVED |
| At US$1,020,000/t (17 tankers) | **US$110.16M** | DERIVED |

Label: every figure in this table DERIVED.

| Hardware basis | Mass (t) | Payback (days) | 6-month mass leverage (108.0 t ÷ mass) |
|---|---|---|---|
| ZBO only, N+2, model array | 2.857 | 4.76 | 37.80× |
| Full added, N+2, incl. MLI, roll-out solar array, housekeeping, mast | 4.209 | **7.01** | **25.66×** |
| Full added, N+1, incl. MLI, roll-out solar array, housekeeping, mast | 4.124 | 6.87 | 26.19× |

Hardware purchase cost is not included: **UNKNOWN**.

---

### 6.4 Rev 1.5 Block 3 / V3 cost figures and Mars-refueling capacity (26 Dec 2026)

**Load-dependent cost figures recomputed on 1,600 t (1,927,901 L).** Same method and launch-cost bases as Rev 1.4 (§1.3, §6.1). DERIVED.

| Item | Rev 1.4 (Block 2, 1,500 t, history) | Rev 1.5 (Block 3 / V3, 1,600 t) | Label |
|---|---|---|---|
| Amortised boil-off price, Scenario A ($45M/hit) | $24.90/L | **$23.34/L** | DERIVED from ASSUMED launch amortisation |
| Amortised boil-off price, Scenario B ($90M/hit) | $49.80/L | **$46.68/L** | DERIVED from ASSUMED launch amortisation |
| Amortised boil-off price, Scenario C ($3.6M/hit) | $1.99/L | **$1.87/L** | DERIVED from ASSUMED launch amortisation |
| Passive boil-off cost, Scenario A | $18,000/day; $6.57M/year | **$16,876/day; $6.160M/year** | DERIVED from ASSUMED |
| Passive boil-off cost, Scenario B | $36,000/day; $13.14M/year | **$33,752/day; $12.319M/year** | DERIVED from ASSUMED |
| Passive boil-off cost, Scenario C | $1,440/day; $0.526M/year | **$1,350/day; $0.493M/year** | DERIVED from ASSUMED |
| Delivered orbit-fuel loss, 0.60 t/day at US$900,000/t | US$540,000/day | US$540,000/day (unchanged: 16 launches × US$90.0M ÷ 1,600 t = US$900,000/t) | DERIVED |

**Delivered orbital propellant price, 16 to 18 tanker launches to fill one 1,600 t depot.** DERIVED: total launch cost ÷ 1,927,901 L; components allocated by mass share (78 % LOX, 22 % LCH4).

| Tanker launches, at US$90.0M/launch (PUBLISHED) | Total fill cost | Blended | LOX (78 % mass) | LCH4 (22 % mass) | Label |
|---|---|---|---|---|---|
| 16 launches (zero boil-off) | $1.440B | **$746.93/L** | **$1,026.90/L** | **$379.80/L** | DERIVED |
| 17 launches (passive MLI) | $1.530B | **$793.61/L** | **$1,091.08/L** | **$403.54/L** | DERIVED |
| 18 launches (one spare launch) | $1.620B | **$840.29/L** | **$1,155.26/L** | **$427.28/L** | DERIVED |

At US$45.0M/launch (ASSUMED) every figure halves: 16 launches $720.0M, $373.46/L; 17 launches $765.0M, $396.80/L; 18 launches $810.0M, $420.15/L (DERIVED from ASSUMED).

**Total fuel value to refill one arriving Block 3 / V3 Ship at Ship Station.** DERIVED. Residual fuel on arrival: UNKNOWN (Rev 1.4 §6.1).

| Refill case | Propellant | Litres | At US$90.0M/launch, 16–18 tankers | Label |
|---|---|---|---|---|
| Full tank, 100 % | 1,600.0 t | 1,927,901 L | **$1.440B–$1.620B** | DERIVED |
| 95 % top-up (ASSUMED) | 1,520.0 t | 1,831,506 L | **$1.368B–$1.539B** | DERIVED from ASSUMED |
| 7/8 tank, 87.5 % (ASSUMED) | 1,400.0 t | 1,686,913 L | **$1.260B–$1.418B** | DERIVED from ASSUMED |
| 6/8 tank, 75.0 % (ASSUMED) | 1,200.0 t | 1,445,925 L | **$1.080B–$1.215B** | DERIVED from ASSUMED |

**Visiting Mars-bound Starship: capacity check (before transfer losses).** Transfer losses are UNKNOWN (§7.3), so every margin below is before losses.

Label: depot loads PUBLISHED; refill fractions ASSUMED (Rev 1.4 §6.1); margins and ratios DERIVED.

| Visiting Mars-bound Block 3 / V3 Ship needs | Propellant needed | Ship Station — Orbital Depot, 1,600 t | Margin | Booster Station bulk depot, 3,650 t (comparison only) | Margin |
|---|---|---|---|---|---|
| Full tank, 100 % | 1,600 t | Covers it | **0 t** | Covers it | **+2,050 t** |
| 95 % top-up | 1,520 t | Covers it | **+80 t** | Covers it | **+2,130 t** |
| 7/8 tank | 1,400 t | Covers it | **+200 t** | Covers it | **+2,250 t** |
| 6/8 tank | 1,200 t | Covers it | **+400 t** | Covers it | **+2,450 t** |

- **Two-tier architecture note (comparison, not a decision).** One Ship Station — Orbital Depot at 1,600 t holds **one** full Block 3 / V3 Mars Ship load, with zero margin at 100 % before transfer losses. The Booster Station bulk depot holds 3,650 t (2,846.92 t LOX + 803.08 t LCH4, DERIVED at mixture ratio 3.545; Booster Station Rev 1.6 / Rev 1.7 draft), which is **2.28×** one 1,600 t V3 Ship (3,650 ÷ 1,600 = 2.28125): **two full Mars Ships** with **+450 t** spare before transfer losses, or +610 t spare if each Ship needs a 95 % top-up (DERIVED). One possible split of roles is Booster Station as the bulk Mars fuel hub and Ship Station as the transfer / crew node. That split is **not studied and not decided**: UNKNOWN, open for Craig Hoenderop.
- Rev 1.4 history: on the Block 2 1,500 t basis, the depot was 100 t short of a full 1,600 t Block 3 Ship and 20 t short of a 95 % top-up (DERIVED).
- Mars refueling is not yet studied in Booster Station either.

## 7. Propellant transfer (Rev 1.5)

### 7.1 Rev 1.4 status (history)
Rev 1.4 left the Ship Station transfer method, line bore, docking interface, seal, settling, duration and transfer losses UNKNOWN, and recorded the Booster Station transfer rule only as a separate Booster-only reference. The Rev 1.4 table is kept below.

How propellant moves into and out of the Ship Station orbital depot is not decided. No Ship Station transfer decision is on record, and §8.1 item 2 records that no Ship Station docking and seal specification exists.

| Item (Ship Station orbital depot) | Status | Label |
|---|---|---|
| Transfer method (pressure-fed, pump-fed or other) | Not decided | UNKNOWN |
| Transfer line bore | Not decided | UNKNOWN |
| Docking interface, location and seal | No Ship Station spec exists (§8.1 item 2) | UNKNOWN |
| Transfer duration per tanker or per departing Ship | Not computed; depends on method and bore | UNKNOWN |
| Transfer losses (chilldown, vent, line residuals) | Not computed | UNKNOWN |
| Propellant settling method in zero-g | Not decided | UNKNOWN |

**Booster Station reference (Booster Station only, not carried over).** Booster Station Rev 1.6 states, for Booster Station: pressure-fed, eclipse / shadow-only transfer, 0.25 m bore, LOX and LCH4. This paper's scope excludes Booster Station transfer rules (§Scope and exclusions), so that rule is recorded here only as a separate reference. Whether the Ship Station orbital depot should use the same pressure-fed, eclipse / shadow-only transfer and 0.25 m bore is open for Craig Hoenderop's decision.

The §5 fill counts count tanker visits into the depot; they do not set a transfer method, bore or duration.

---


### 7.2 Rev 1.5 leeward docking and quick-disconnect (QD) architecture

Sources: Block 3 published docking-interface sources (`research/starship-docking-interface-sources.md`, checked 29 Nov 2026) and the local v2 Block 3 render scene (`renders/ship-station-orbital-depot-rev14/work/anim_v2/v2_scene.py`, 26 Dec 2026). The render scene is a visual model; its dimensions are model values, not published hardware values.

| Item | Rev 1.5 draft baseline | Source and label |
|---|---|---|
| Docking side | Leeward side of the depot | PUBLISHED, SpaceX "Introducing Starship V3", 12 May 2026: "Four docking drogues have also been added on the leeward side of the vehicles to enable docking with other Starships, along with propellant feed connections for ship-to-ship propellant transfer." |
| Docking sockets / drogues | **Four** leeward docking sockets (drogues): forward pair at clock 140° / 220°, x ≈ 34.5 m; aft pair at clock 156° / 204°, x ≈ 2.55 m (x measured from the aft skirt edge) | Four leeward drogues: PUBLISHED (SpaceX, 12 May 2026). Two in the payload-bay section and two aft: PUBLISHED (secondary report), NASASpaceflight, 15 May 2026. Clock angles and x stations: v2 render scene model values, ASSUMED (engineering estimate) |
| Probe / drogue roles | Visiting tanker adds docking probes; the depot carries the drogue side | Tankers "with the addition of docking probes": PUBLISHED (SpaceX HLS update, 30 Oct 2025). Depot = drogue side: INFERENCE in the source file, not stated by SpaceX. Whether the drogues are unpowered or have powered latches: UNKNOWN |
| Twin centre downrunners | **Two** half-round centre downrunners on the leeward face, clocks 167° / 193°, x = 2.4–35.0 m | v2 render scene model values (from the locked V3 leeward feature library), ASSUMED (engineering estimate). Published dimensions: UNKNOWN |
| Fixture hardpoints | Connecting / fixture hardpoints: latch blocks with capture pins beside each docking socket | v2 render scene, visual model. Hardware design, count rating and loads: UNKNOWN |
| Transfer connection | **One leeward aft split QD plate**, split between LCH4 and LOX, dead-centre leeward at 180°, **x = 2.6–3.5 m**, main connectors at about x = 3.0 m, between the aft drogue pair | Split QD plate between the aft pair, intended to support in-space refueling: PUBLISHED (secondary report), NASASpaceflight, 15 May 2026. Ground loading connection updated for on-orbit transfer: PUBLISHED (SpaceX, 30 Oct 2025). x = 2.6–3.5 m: v2 render scene model value |
| Common corridor with Booster Station | Booster Station carries its single split LCH4 / LOX QD plate dead-centre leeward at 180°, **z = 2.6–3.5 m**, with docking / locating ports at the same clock angles and stations (Booster Station Rev 1.7 local draft, leeward layout) | The Ship Station x = 2.6–3.5 m corridor matches the Booster Station z = 2.6–3.5 m corridor, so one visiting Starship can dock to either depot at the same QD station (DERIVED from the two layouts). Booster Station uses four male tapered docking / locating pins; Ship Station's v2 scene shows drogue sockets with fixture hardpoints. Whether the visiting Ship's probe side mates with both without change: UNKNOWN |
| Split nose cone | Not part of docking or transfer | Decision-Log Entry 013; §3.6 Rev 1.5 note |

### 7.3 Rev 1.5 transfer operating baseline (eclipse / shadow-only LOCKED; method and bore provisional)

| Item (Ship Station — Orbital Depot) | Rev 1.5 draft status | Label |
|---|---|---|
| Transfer method | Pressure-fed (no electric transfer pumps on the depot; drive is tanker / depot pressure difference) | [PROVISIONAL / ASSUMED], carried from Booster Station's locked 1 Dec 2026 rule |
| Transfer timing | Eclipse / shadow-only (Earth umbra, dark side of Earth): settle, chill and flow, and all refueling, inside Earth's shadow | **LOCKED (Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT)**: "No, stay in the dark side of the earth for refueling." Matches Booster Station's shadow-only rule |
| Transfer line bore | 0.25 m, LOX and LCH4 | [PROVISIONAL / ASSUMED], carried from Booster Station |
| Ship-to-Ship QD seal specification | Not specified | UNKNOWN |
| Transfer rate | Not computed | UNKNOWN |
| Transfer duration per tanker or per visiting Ship | Not computed; depends on rate, settling and eclipse length | UNKNOWN |
| Vapour-return and chilldown losses | Not computed | UNKNOWN |
| Line residuals and transfer losses | Not computed | UNKNOWN |
| Zero-g settling method and settling propellant cost | Not decided; while docked, a small acceleration from thrusters or ullage settling may be needed | UNKNOWN |
| Docking loads, latch and separation | Not specified | UNKNOWN |

- **Eclipse / shadow-only refueling: LOCKED (Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT).** Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT: "No, stay in the dark side of the earth for refueling." All Ship Station — Orbital Depot refueling and propellant transfer happens on the dark side of Earth (Earth's shadow / umbra). This matches Booster Station's shadow-only rule.
- The pressure-fed method and 0.25 m bore stay [PROVISIONAL / ASSUMED], carried so the paper has a working transfer baseline to engineer against. They are **not** covered by the 5:57 PM AEDT lock and stay open for Craig Hoenderop's sign-off.
- Exact seal, rate, duration, vapour-return / chilldown losses and settling cost stay UNKNOWN until detailed fluid and docking engineering is done. No value is estimated here.

### 7.4 Rev 1.5 visiting Ship, docked operations and Mars refueling

Capacity of the depot against a visiting Mars-bound Block 3 / V3 Ship, and the two-tier comparison with the Booster Station bulk depot, are in §6.4.

| # | Open item | Status | Label |
|---|---|---|---|
| a | **Docked sun-facing attitude and radiator deep-space view factor** with a visiting Ship attached: whether the docked pair can hold the sun-facing attitude, and whether the visiting Ship blocks the radiator band's view to deep space (§3.6 gate 13 is already UNKNOWN) | Not modelled | UNKNOWN |
| b | **Leeward clearance** between the visiting Ship's QD and docking hardware and the depot's twin centre downrunners, radiator band and MLI blanket | Not checked | UNKNOWN |
| c | **Active cryocooler endurance past 31 days** for a hold through a 6-month Mars window: longest published run of the flight-class 90 K high-capacity unit is 31 days (744 h), ground (§3.5) | Not demonstrated | UNKNOWN |
| d | **MLI attachment hardware** (fasteners, adhesives, stand-offs, quilting, seams) and exterior MLI survival under launch loads (Decision-Log Entry 016, 26 Dec 2026) | Not designed | UNKNOWN |
| e | Visiting Ship full load and arrival residual | Arrival residual not published | UNKNOWN |
| f | Mars-window tanker top-up plan and multi-depot supply | Not studied | UNKNOWN |

## 8. Uncertainties

### 8.1 Open items (none is decided except item 5, settled by Craig Hoenderop's call; nothing is assumed to settle the rest)
1. **TPS, flaps and engines.** No source decides whether the depot Ship keeps them. The reported 161 t dry mass is for the flight vehicle. The Booster Station's tile deletion is a Booster design choice and is not carried over.
2. **Docking and seal specification.** No Ship Station spec exists.
3. **Ship Station layout and architecture.** None exists.
4. **MLI over the TPS.** How the blanket sits over tiles, flaps, headers and domes has not been studied: UNKNOWN. The 0.60 t/day (DERIVED) assumes a blanket over 950 m² with no tile interaction.
5. **MLI area: barrel plus both domes.** Settled by Craig Hoenderop's call (14 Dec 2026, 11:43 AM AEDT): 950 m² MLI area (barrel plus both domes) confirmed; both domes wrapped in MLI at 0.745 kg/m²; barrel-only option retired (see §2.1). Current baseline per Craig Hoenderop's call. Craig Hoenderop's stated reason: the forward dome's header tank holds methane for the landing burn, so it must be insulated. **Public-source check (Rev 0.4), a correction to the stated location:** the header tanks are not in the forward dome of the main tanks. They are mounted at the tip of the payload bay. The LOX header tank forms the top of the nosecone, and the methane header tank is attached directly below it (PUBLISHED (secondary report), Wikipedia "Starship (spacecraft)", Payload bay section, https://en.wikipedia.org/wiki/Starship_(spacecraft); no block is named). So the forward header position holds a LOX header and a methane header, not methane only. An older statement by Elon Musk (Feb 2020, prototype era) put the O2 header at the nosecone tip and the CH4 header inside the main CH4 tank (PUBLISHED (secondary report), https://elonmuskarchive.org/posts/1230368684226547713). The two sources differ on where the methane header sits. No SpaceX primary source was found that settles it for Block 2. Header tanks being used for landing: SN8 failed its landing "due to low methane header tank pressure" (PUBLISHED (secondary report), same Wikipedia page). Whether the nosecone header tanks fall inside the 950 m² wrapped area has not been established (see item 4, §8.1). The decision stands as the current baseline.
6. **Dry-mass source.** One reported figure from a weak source (PUBLISHED (secondary report)); range 85–220 t (PUBLISHED (secondary report)).
7. **Tank volumes.** The 1,023 / 792 / 17.8 / 19.4 m³ figures need a primary source (primary source UNKNOWN), and the loaded density needs a decision (1 atm NBP versus subcooled).
8. **LOX / LCH4 boil-off split.** Load-mass split is ASSUMED; other splits are not computed.

### 8.2 Ship Station: User Observation subnote 1, self-caught faults
*User observation by Craig Hoenderop (author), 14 Dec 2026, 6:53 PM AEDT. Recorded as stated; not a design item.*

Across this study, errors were repeatedly caught before publication. Two examples are recorded in this paper's revision lines:
1. **Launch-cost double count** (Rev 0.4, 5:09 PM AEDT): the launch cost was charged once against the LOX litres and again against the LCH4 litres. Corrected to one charge against the whole 1,500 t load (Scenario A $36,000/day → $18,000/day; Scenario B $72,000/day → $36,000/day).
2. **V3 / Block 2 / Block 3 reference mix-up** (Rev 0.3 and Rev 0.4, 5:11 PM AEDT): "V3 Ship" wording on a Block 2 basis, and a Block 3 dry mass (172 ± 5.3 t, IFT-12) used in Ship Station figures. Corrected to Block 2 wording and 161 ± 3.6 t (PUBLISHED (secondary report), Block 2, IFT-7 to IFT-11).

Craig Hoenderop's note: these self-corrections should be tracked as part of the Total Recall workstream, for two reasons. They show where blind spots form, and the current durable memory does not retain them once the fix lands.

Peer observation: see Ship Station: User Observation subnote 2 (Fault 4), subcooling managed by orbital timing, in the faults list. Peer observation: see §8.3, Ship Station: User Observation subnote 3, total recall is essential.

### 8.3 Ship Station: User Observation subnote 3, total recall is essential
*User observation by Craig Hoenderop (author), 14 Dec 2026, 9:19 PM AEDT. Recorded as stated.* Craig Hoenderop flagged tonight that total recall is essential. Self-caught faults (subnote 1) and orbital-timing insights such as the subcooling one (subnote 2, under Fault 4) keep evaporating from durable memory once they are fixed or recorded. Peer observation to §8.2, Ship Station: User Observation subnote 1, self-caught faults.


### 8.4 Ship Station: ZBO open items (Rev 0.9)

1. Ship Station housekeeping power and existing power baseline: UNKNOWN.
2. Whether the Ship keeps TPS tiles, flaps and engines: UNKNOWN (§8.1 item 1).
3. Array placement on the Ship, and hull-wrap delivered power: UNKNOWN. No Ship Station layout exists (§8.1 item 3).
4. Ship broad-area-cooling tube mass: ASSUMED (engineering estimate) by area scaling (0.139 t); no Ship-specific figure.
5. 5-year reliability for 12 Ship Station cooler units (N+2): UNKNOWN, not re-run.
6. ZBO hardware purchase cost: UNKNOWN.
7. LOX/LCH4 heat split (volume share used; load-mass split gives 13.244 kWe, 2.871 t, 4.79 days, DERIVED): not decided.
8. Booked 0.60 t/day vs leak-derived 0.589 t/day reference (both DERIVED): not decided.
9. Which cooler basis to carry as central: not decided.
10. Ship Station ascent / insertion with ZBO mass aboard: UNKNOWN, a stack-level item, not computed.

### 8.5 Ship Station: open items from the 22 Dec 2026 studies (Rev 1.0)

1. 6-month continuous run of the flight-class 90 K high-capacity cooler: **UNKNOWN** (longest published 31 days / 744 h, ground).
2. Multi-unit parallel BAC manifold and zero-g tank integration at 1.95 kW: **UNKNOWN**.
3. Ship Station single-launch trajectory / orbit-insertion closure: **UNKNOWN**, a stack-level item.
4. Hull configuration: TPS tiles, flaps, engines stay or strip: **UNKNOWN**.
5. Ship-specific housekeeping power (1.5 kWe carried from Booster Station): **UNKNOWN**.
6. Source of the 1.7 t per V3 payload satellite lower bound: **UNKNOWN**.
7. Whether the 35 t Block 2 payload figure is reusable or expendable: **UNKNOWN**.
8. Mast + SADA + harness vendor mass (0.15–0.35 t sensitivity band, ASSUMED (engineering estimate)): **UNKNOWN**.
9. Mast mechanism choice (forward-hinged flip or telescoping mast / forward slide): **UNKNOWN**, awaiting design.
10. roll-out solar array deployment mechanical UNKNOWN items: §3.6 list, 15 items.
11. ZBO hardware purchase cost: **UNKNOWN**.
12. Annual solar-array degradation rate (only the lumped 5-year 0.90 factor is in the model): **UNKNOWN**.
13. §8.4 item 1 (housekeeping power and existing power baseline): housekeeping is now carried at 1.5 kWe from Booster Station (§2.4); a Ship-specific figure stays **UNKNOWN**.
14. §8.4 item 3 (array placement): the nose-bay mast deployment is now studied (§3.6); mechanism design stays **UNKNOWN**.
15. On-orbit cryocooler swap-out / replacement architecture and Starship tanker fill cadence against the 1-month (31-day) provisional ZBO window (1.8–2.1 days/tanker for 15–17 launches vs 3.5–4 months at 1/week): **UNKNOWN**.

---

### 8.6 Ship Station — Orbital Depot: Rev 1.5 open items (26 Dec 2026)

1. Block 3 / V3 Ship dry mass for the depot: **UNKNOWN**. Rev 1.4 carries the Block 2 weak-source 161 ± 3.6 t (§2.2); the Block 3 figure 172 ± 5.3 t (IFT-12, PUBLISHED (secondary report)) was set aside in Rev 0.4. Dry-mass and total-mass tables are not recomputed on Block 3 in this draft.
2. Block 3 Ship height: the v2 render scene uses 52.1 m as model scale only. A Block 3 height source is not re-checked here: **UNKNOWN** for this draft.
3. Block 3 MLI area against the 950 m² baseline: **UNKNOWN**.
4. Split nose-cone separation mechanism, split plane, disposal of the halves, and §3.6 gate 5 recheck: **UNKNOWN**.
5. Transfer rule: eclipse / shadow-only (dark side of Earth) refueling is **LOCKED (Craig Hoenderop, 26 Dec 2026, 5:57 PM AEDT)**. Pressure-fed method and 0.25 m bore: [PROVISIONAL / ASSUMED], awaiting Craig Hoenderop's decision.
6. QD seal, transfer rate, duration, vapour-return / chilldown losses, line residuals, zero-g settling method and settling propellant cost: **UNKNOWN** (§7.3).
7. Probe / drogue roles and latch type; visiting-Ship compatibility with both depot interfaces: **UNKNOWN** (§7.2).
8. Docked sun-facing attitude and radiator view factor with a visiting Ship attached: **UNKNOWN** (§7.4 a).
9. Leeward clearance between visiting Ship hardware and depot downrunners, radiator band and MLI: **UNKNOWN** (§7.4 b).
10. Active cryocooler endurance past 31 days for a 6-month Mars-window hold: **UNKNOWN** (§7.4 c).
11. MLI attachment hardware (Decision-Log Entry 016): **UNKNOWN** (§7.4 d).
12. Two-tier Mars supply architecture (Booster Station bulk hub, Ship Station transfer / crew node): **UNKNOWN**, not decided (§6.4).
13. Rev 1.5 Block 3 figure sheets: not made in this draft.
14. **OPEN — ascent pin-load reconciliation (§3.7.11):** Allen's `3.26 kN` ascent pin load against Tsiolkovsky's `6.45 kN` ascent pin load. Not reconciled; the captive snap-lock size stays open until it is.
15. Payload-bay free volume and vents other than the `3.0 mm` porthole seam (§3.7.11): **UNKNOWN**. Decides whether the snap-lock survives ascent.
16. Snap-lock hold factor `1.5` vs `2.0`, snap-lock alloy strengths at `+204 °C` / `−130 °C`, and carriage load share (§3.7.11): **UNKNOWN** / ASSUMED, not closed.

**Still open for Craig Hoenderop's decision:** sign-off of the Block 3 / V3 1,600 t basis in the paper; sign-off of the provisional pressure-fed method and 0.25 m bore (the eclipse / shadow-only rule is locked); the two-tier Mars architecture; and publication of Rev 1.5 (published 28 Dec 2026).

## 9. Methods and labels

### 9.1 Labels
Every number carries one of four provenance labels: **PUBLISHED**, **DERIVED**, **ASSUMED** or **UNKNOWN**. **PUBLISHED**: taken from a cited primary public source. **PUBLISHED (secondary report)**: taken from a secondary, independent or unverified public report, not a primary source; Rev 1.3 used a separate tag for this class, and Rev 1.4 writes it PUBLISHED (secondary report) so the source class stays visible. **UNKNOWN**: not sourced, not computed or not decided. **ASSUMED (engineering estimate)** marks a stated engineering estimate. Gate verdicts YES / NO are verdicts, not provenance labels. Where a table has no label column, a label note directly above or below the table gives the provenance of its figures. **DERIVED**: computed from labelled inputs; "DERIVED from ASSUMED" means at least one input is assumed. **ASSUMED**: a stated assumption, not a source value. Figures are exact as computed; nothing is rounded to soften it.

---

## Faults flagged in drafting (Rev 0.1 review)

1. **RESOLVED in Rev 0.7. Ship Station core inputs are now on GitHub main (checked 14 Dec 2026, 9:19 PM AEDT).** MLI-Boiloff-Study PR #4 (https://github.com/Craignut/MLI-Boiloff-Study/pull/4) merged to main at 5:43 PM AEDT on 14 Dec 2026 (merge commit 1849fc7). Main now holds file 01 Rev 1.3, file 04 Rev 1.8 and file 05 Rev 1.5, under the original file names. Both core inputs are on main. File 01 Rev 1.3 carries the 1,500 t baseline litres and $/L, removes the LH2 rows, and keeps the 1,530.0 t as a DERIVED cross-check only. File 04 Rev 1.8 moves the Ship rows to the Ship Station's 0.60 t/day and adds §5, the 0.60 t/day derivation. *Still not on GitHub:* files 06 and 07 (not in the main listing, checked 9:19 PM AEDT). *Not updated in this revision:* this paper's citations of file 01 Rev 1.2 and file 04 Rev 1.7 §5, the §10.1 source-status notes, and the "prepared locally, not on GitHub" wording for file 05 Rev 1.5 in the Rev 0.4 revision line and §3.3.
2. **RETIRED in Rev 0.2.** ~~The 950 m² area is back-calculated from 1.95 kW, not sourced. Dome insulation not settled. The 0.54 t barrel-only option has no boil-off rate of its own yet.~~ Retired by Craig Hoenderop's call (14 Dec 2026, 11:43 AM AEDT): both domes are wrapped in MLI, so the barrel-only option is retired. *Still stands as a sourcing note:* the 950 m² area is back-calculated from the 1.95 kW total; no source states it (see §2.1).
3. **The 1.95 kW is the Ship's own figure.** The 1 W/m² + 1 kW method is shared with Booster Station, but the 1.95 kW total (DERIVED from ASSUMED inputs) belongs to the Ship's 950 m² only.
4. **The tank volumes have no primary source,** and the 1,530.0 t volume-derived cross-check (not the 1,500 t baseline) assumes 1 atm boiling-point density. Subcooled loading would carry more mass in the cross-check.
   - **Ship Station: User Observation subnote 2 (Fault 4), subcooling managed by orbital timing.** *User observation by Craig Hoenderop (author), 14 Dec 2026, 9:18 PM AEDT. Recorded as stated. These are Craig Hoenderop's stated values; none of them has been checked against a source or computed in this paper.* Subcooled propellant (LOX chilled below its 1 atm boiling point, about 5 % denser) can be sustained across a full dark orbit, because the radiative sink to deep space (about 3 K), together with good MLI insulation, sets the equilibrium temperature with no solar top-up. The sun-side pass then self-thaws the propellant without heaters. So subcooling is managed by orbital timing rather than by active thermal control: load at the right orbital phase, so that the density at burn matches the mission need. *Not yet reconciled:* how this sits against the 1.95 kW heat-leak basis (§3.2) and the 0.60 t/day boil-off (§3.3) has not been studied. Peer observation: see §8.2, Ship Station: User Observation subnote 1, self-caught faults.
5. **The 161 t dry mass is a weak source.** It's a community Reddit analysis of the Block 2 flight data (read directly), not a SpaceX figure. Adding the MLI on top assumes the 161 t doesn't already include any. (Rev 0.4: replaced the 172 t Block 3 figure.)
6. **RESOLVED in Rev 0.2.** The section order differed from the scope. The scope had section 1 as the vehicle and section 2 as mass; Rev 0.1 wrote them as introduction and design basis. Resolved by the Rev 0.2 reorder to the scoped outline.

---

## 10. Sources and revision history

### 10.1 Source status
- **MLI-Boiloff-Study file 05:** GitHub main holds Rev 1.3 (PR #3, https://github.com/Craignut/MLI-Boiloff-Study/pull/3, merged 1:22 PM AEDT on 14 Dec 2026), with visits, losses and costs still on the 1,530.0 t basis. The dollar figures in this paper are from file 05 Rev 1.5, prepared locally on 14 Dec 2026 and not on GitHub. Earlier, PR #2 (https://github.com/Craignut/MLI-Boiloff-Study/pull/2) merged Rev 1.2 at 11:28 AM AEDT on 14 Dec 2026 (UTC 00:28:11).
- The 1,530.0 t cross-check (file 01 Rev 1.2) and the 0.60 t/day derivation (file 04 Rev 1.7 §5) exist **only locally**. GitHub main (checked 14 Dec 2026, 5:03 PM AEDT) holds file 01 Rev 1.1 (1,170 t / 330 t loads; litres and $/L not recomputed; LH2 56.1 t rows still present) and file 04 Rev 1.2 (1,500 t Ship load; Booster Station rate on Ship rows; no §5). Corrected files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5 are prepared locally and are not on GitHub. Files 06 and 07 are not on GitHub.
- The Booster Station Schematics Rev 1.2 (11 Dec 2026) exists only locally. Rev 1.1 is the version on GitHub, and the one cited here.
- Nov 2026 paper: Starship_Boil-off_Hoenderop_Nov2026.pdf (Craig Hoenderop, November 2026).

### 10.2 Revision history

**Rev 1.5 (26 Dec 2026, AEDT).** Switched the Ship Station — Orbital Depot basis from Block 2 (1,500 t) to Block 3 / V3 (1,600 t) with the split nose cone (Decision-Log Entry 013); solar arrays kept as twin roll-out blankets (Entry 015). Split recomputed: 1,248 t LOX + 352 t LCH4 at 3.54545... : 1. Fill counts recomputed: 16 visits zero boil-off; 17 visits passive MLI at 6-day and 2-day cadences. Load-dependent cost figures recomputed (§6.4). Added §5.1, §6.4 (Mars-refueling capacity and two-tier note), §7.2–§7.4 (leeward docking and QD architecture, provisional transfer baseline, docked-operations open items) and §8.6 (Rev 1.5 open items). **Update, 26 Dec 2026, 5:57 PM AEDT:** Craig Hoenderop locked the eclipse / shadow-only (dark side of Earth) propellant transfer rule ("No, stay in the dark side of the earth for refueling."); §7.3 and §8.6 item 5 updated. Pressure-fed method and 0.25 m bore remain [PROVISIONAL / ASSUMED]. Rev 1.4 stays published and unchanged in `Craignut/starship-station`.

**Rev 1.5 update (27 Dec 2026).** Added §3.7, twin-skin architecture and rescaled ZBO mass and power, carrying Booster Station Rev 1.7's concentric second-skin architecture onto Ship Station Block 3 after Craig Hoenderop locked Ship Station as a one-way permanent orbital depot (27 Dec 2026, 9:54 AM AEDT). Script: `calc_twin_skin_ship.py`.

**Rev 1.5 update (27 Dec 2026, 10:00 AM AEDT lock).** §3.7.4 and §3.7.5 re-sized on the consolidated 1 kW reverse-turbo-Brayton compressors of Booster Station Rev 1.7 §2.9 / §3.12 (preferred 3 + 1 × 1 kW; 3 + 2 × 1 kW sensitivity; sealed heat-pipe radiator panels). The 170 W-class rows are kept as a superseded reference.

**Rev 1.5 update (27 Dec 2026, 10:03 AM AEDT lock).** §3.7 promoted 3 + 2 × 1 kW to the primary working baseline (3 + 1 × 1 kW kept as lighter N+1 sensitivity). Added §3.7.7 (compressor mounting location and sealed heat-pipe freeze check) and §3.7.8 (Block 4 Ship length sensitivity).

**Rev 1.5 update (27 Dec 2026, 11:56 AM AEDT lock).** §3.7.7 updated with the locked mid-body common-dome ring mounting for the 3 + 2 × 1 kW compressors and the LEO eclipse sealed heat-pipe freeze calculation (`calc_eclipse_heatpipe.py`).

**Rev 1.5 update (27 Dec 2026, 12:11–12:12 PM AEDT direction).** Added §3.7.9, zero-exposed-plastic UV and atomic-oxygen protection requirement and mass penalty.

**Rev 1.5 update (27 Dec 2026, 2:47 PM AEDT architecture revision).** Added §3.7.10, factory nose cone, internal payload-bay stowage, and Pez-slot C-arm deployment (Craig Hoenderop concept, 27 Dec 2026): factory standard Starship nose cone retained and split nose cone deleted for Ship Station; both 3.1 m solar rolls and all five 3 + 2 × 1 kW compressors stowed in the 8.0 m payload bay on the forward bulkhead deck; letterbox exit through the leeward Pez slot, 90° rotation, twin C-arms with centre eyelet or ball joint driven by a single lead-screw actuator swinging the wings to the rear third of the barrel, lead-screw non-back-drivable self-locking, and a rotary sun-pointing axis. Cross-reference notes marked SUPERSEDED BY §3.7.10 added in §3.6 and §3.7.7; earlier text kept. Mass rollup unchanged at 7.697 t nominal / 8.392 t conservative because the C-arm, actuator and drive masses are not yet sized (UNKNOWN). Booster Station Rev 1.7 untouched (no cargo bay; keeps its jettisonable split nose cone). Added Allen's thermal check of the closed factory nose cone and internal payload-bay compressors (§3.7.10 item 5): coated closed nose cone PASSES at 82–90 W forward-dome leak, bare 304L nose cone FAILS at 391–534 W; passive bare bay HARD FAILS, bay with cold plates + white exterior + high-ε interior PASSES; radiator band PASSES at 16.0–17.5 kWe and is short by 1.3 kW at 19.0 kWe; four mandatory items booked with mass UNKNOWN. Added the inward-upward Pez-door swing-arc / retract keep-out volume as a hard internal packaging constraint (§3.7.10 item 6; Craig Hoenderop constraint relayed 2:50 PM AEDT); internal hinge / retract geometry UNKNOWN, not visible in the reference photos.

**Rev 1.5 update (27 Dec 2026, 8:02 PM AEDT — Option B2 pneumatic drive lock).** Craig Hoenderop locked **Option B2 onboard `GCH₄` ullage tap pneumatic deployment drive** (`~5.1–12.4 kg`, `~7.8–24.0 g` `GCH₄` at `0.5 MPa`, `~1–4 s` Pez-slot pump-down, redundant post-lock shutoff after dual `180°` collar pins lock) in §3.7.10 item 7, discarding the electric lead screw (`~10–21 kg`). Logged with 42 (Records). Twin C-bracket Blender re-render by Bonestell remains held pending Craig Hoenderop's sketch.

**Rev 1.5 update (27 Dec 2026, 8:11 PM AEDT — LOCKED DESIGN REVERSAL: Two-door Port/Starboard linear deployment).** Craig Hoenderop formally locked the new linear solar deployment baseline in §3.7.10 item 8 and dumped the previous single Pez-door C-bracket standard: two opposed hull doors (port and starboard) open and push the rolls straight out linearly (Option B2 `GCH₄` pneumatic) — zero pivot, zero arc, zero C-bracket. Principle first (Bonestell Blender two-door straight-out push study dispatched), solar panels second. Logged with 42 (Records).

See the revision history at the top of this paper (Rev 0.1 to Rev 1.3).

---

## 11. Ship Station: working conclusions (Rev 0.9, with Rev 1.0 additions)

1. **Primary working baseline: MLI + active cryocoolers (zero-loss orbit fuel).** Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Passive MLI (0.60 t/day) is retained as the reference case the coolers cancel.
2. Cancelling the 1.95 kW leak takes 13.099 kWe (cryocooler supplier N+2 central). DERIVED.
3. ZBO hardware adds 2.857 t (station-heritage battery) or 2.697 t (modern), bringing dry mass with MLI from 161.71 t to 164.567 t (space station). DERIVED.
4. The ZBO mass is repaid by 4.76 days of avoided boil-off, worth $2.571M–$2.914M of orbit fuel at US$90.0M/launch across 15–17 tankers. Over 5 years 1,095.0 t is kept, worth $985.5M–$1,116.9M. DERIVED.
5. Packaging fits by length: radiator band 3.347 m full wrap or 6.694 m leeward half wrap within the Ship cylindrical barrel (52.1 m overall height; exact clear barrel length UNKNOWN); wings 2 × 45.122 m² or a 10.027 m side-on hull wrap. Array placement and hull-wrap delivered power remain UNKNOWN. Packaging lengths DERIVED.
6. Open items in §8.4 stay UNKNOWN until sourced or decided.

**Rev 1.0 additions (22 Dec 2026, working baseline awaiting Craig Hoenderop's sign-off to lock):**

7. With housekeeping (1.50 kWe) added, the continuous load is 14.599 kWe; 2 roll-out solar-array wings (56.0 kW BOL) leave 21.094 kW BOL spare (37.67 %). Added mass on ascent is 4.209 t (N+2) or 4.124 t (N+1), 12.02 % of the 35 t Block 2 reference and 8.77 %–10.32 % of Flight 16's 40.8–48.0 t: **YES** by payload margin.
8. 6-month functional scope: 108.0 t saved in 180 days (US$97.20M–$110.16M); full added mass repaid in 7.01 days (N+2) or 6.87 days (N+1). Thermal capacity, power, battery (2,804.8 cycles), radiator, redundancy (N+1, N+2) and payload margin: **YES**. A demonstrated 6-month run of the flight-class 90 K high-capacity cooler: **UNKNOWN** (longest published 31 days / 744 h). Zero-g multi-cooler BAC manifold integration, trajectory closure (orbit-insertion closure, a stack-level item) and hull configuration: **UNKNOWN**.
9. roll-out solar array deployment: stowed fit in the 8.0 m nose bay **YES**; Pez slot **NO**; clamshell door **UNKNOWN**; jettisonable nose cap **YES**. Rigid aft-hinged mast **NO** (3.5 m short); forward-hinged 180° flip (hinge station ≥ 10.37 m) or telescoping mast / 3.5 m forward slide closes it by geometry. Deployed wings clear the hull by 0.500 m through 360° SADA rotation. Mechanism choice, deployment dynamics and the §3.6 mechanical items stay **UNKNOWN**.
10. **Rev 1.3 (24 Dec 2026):** The **1-month (31-day / 744 h)** active cryocooler runtime is carried as a **conservative demonstrated floor, not a replacement or swap-out schedule**: the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years, with anything past 31 days treated as a bonus and no 1-month swap-out implied (6-month figures retained as an unproven sensitivity). For cadence context, a 1,500 t fill (15–17 tankers) fits inside the 31-day floor at ~1 tanker every 1.8–2.1 days (at 1 tanker/week, fill takes 3.5–4 months, operating in the unproven bonus regime). N+2 redundancy (14 coolers installed, 12 running, 2 spares) covers 2 failures without swap-out; on-orbit cooler replacement is **UNKNOWN** (not yet designed in). Working baseline, not locked; no PDF.

---

## Figures (Orbital Depot Rev 1.4, deterministic Blender `bpy`)

**Rev 1.5 figure note (published 28 Dec 2026).** The three figures below are the published Rev 1.4 Block 2 sheets, kept as history and shown in sheet order 01 to 03. They show the 1,500 t Block 2 load and the one-piece nose cap, which Rev 1.5 supersedes with the 1,600 t Block 3 / V3 basis and the split nose cone. No Rev 1.5 Block 3 figure sheet is made in this draft. The local v2 Block 3 orbit-and-deployment clip (`renders/ship-station-orbital-depot-rev14/04_ship_station_orbital_depot_v2_block3_orbit_deploy_clip.mp4`) shows the Block 3 basis, split nose cone, twin roll-out blankets and leeward interface; it is local only and not embedded.

Three Ship Station orbital-depot figures, made on 26 Dec 2026 with the deterministic Blender `bpy` pipeline, are embedded below in sheet order 01 to 03. Published 26 Dec 2026; not locked. All three show the Block 2 Ship (Ship 33 class) orbital-depot variant only, carry **CONCEPT — not SpaceX hardware**, and carry no personal name. Each figure is 2560 × 1440 px.

The four 24 Dec 2026 Ship Station active-cooling renders embedded in Rev 1.3 stay removed: they show superseded active-cooling geometry of the separate Ship Station active-cooling variant, and one caption called that geometry the "working baseline". They are not orbital-depot figures.

| Order | Sheet | Figure | File |
|---|---|---|---|
| 1 | 01 | On-orbit hero view | `renders/ship-station-rev15/01_ship_station_orbital_depot_rev14_hero_orbit.png` |
| 2 | 02 | ZBO packaging schematic, true-scale orthographic side elevation | `renders/ship-station-rev15/02_ship_station_orbital_depot_rev14_zbo_packaging_schematic.png` |
| 3 | 03 | Nose-cap release and forward roll-out solar-array deployment | `renders/ship-station-rev15/03_ship_station_orbital_depot_rev14_nosecap_wing_deploy.png` |

### 1 — Orbital Depot Rev 1.4, sheet 01: On-orbit hero view

*Block 2 Ship (Ship 33 class); stays on orbit, does not re-enter. Not locked.*

![Figure 1 — Ship Station: Orbital Depot Rev 1.4, sheet 01, on-orbit hero view (26 Dec 2026)](renders/ship-station-rev15/01_ship_station_orbital_depot_rev14_hero_orbit.png)

*Figure 1. On-orbit hero view: MLI blanket wrap 950 m² and 0.71 t (DERIVED area; PUBLISHED (secondary report) mass); radiator band 104.074 m², drawn as a 3.681 m full 360° wrap (axial placement UNKNOWN); 14 active cryocoolers (N+2: 12 running, 2 spare), 2.857 t central ZBO mass (placement UNKNOWN); propellant 1,500 t (1,170 t LOX + 330 t LCH₄); jettisoned nose cap shown released; twin roll-out solar-array wings 2 × 45.122 m², 56.0 kW BOL, 21.094 kW BOL spare, deployed forward of the nose tip. TPS tiles, flaps and engines stay or strip: UNKNOWN; flaps and engine bells are not drawn.*

### 2 — Orbital Depot Rev 1.4, sheet 02: ZBO packaging schematic

*True-scale orthographic side elevation. Block 2 Ship (Ship 33 class).*

![Figure 2 — Ship Station: Orbital Depot Rev 1.4, sheet 02, ZBO packaging schematic, true-scale orthographic side elevation (26 Dec 2026)](renders/ship-station-rev15/02_ship_station_orbital_depot_rev14_zbo_packaging_schematic.png)

*Figure 2. ZBO packaging schematic: 9.0 m OD (PUBLISHED) and 52.1 m overall height (PUBLISHED (secondary report), Block 2); LOX tank 1,170 t and LCH₄ tank 330 t (tank stations and lengths UNKNOWN; internal layout drawn illustrative); radiator band 3.681 m full 360° wrap or 7.362 m leeward 180° wrap; clear cylindrical barrel length (minus nosecone / aft skirt) UNKNOWN; jettisoned nose cap released, opening needed 2.87 m inside the 8.0 m bay, margin 5.13 m (DERIVED), cut plane UNKNOWN; 2 roll-out solar-array wings, length 19.4 m each (PUBLISHED), rectangular wing width drawn 2.326 m = 45.122 m² ÷ 19.4 m (DERIVED; deployed width UNKNOWN); dry mass with MLI 161.71 t, with MLI + ZBO 164.567 t, ascent addition incl. MLI 4.209 t (N+2).*

### 3 — Orbital Depot Rev 1.4, sheet 03: Nose-cap release and forward roll-out solar-array deployment

*Block 2 Ship (Ship 33 class). Not locked.*

![Figure 3 — Ship Station: Orbital Depot Rev 1.4, sheet 03, nose-cap release and forward roll-out solar-array deployment (26 Dec 2026)](renders/ship-station-rev15/03_ship_station_orbital_depot_rev14_nosecap_wing_deploy.png)

*Figure 3. Nose-cap release and wing deployment: released nose cap moved clear of the opening (jettison mechanism and disposal UNKNOWN); forward mast and SADA (forward-hinged 180° flip or telescoping mast / forward slide; mechanism choice UNKNOWN; rigid aft-hinged mast NO, 3.5 m short); one roll-out wing 45.122 m², 28 kW BOL, deployed length 19.4 m (PUBLISHED length, area DERIVED); twin wings 2 × 45.122 m², 56.0 kW BOL, 21.094 kW BOL spare, deployed forward of the nose tip, aft blanket edge 0.500 m forward of the nose tip; deployed pair tip-to-tip span 39.836 m with 0.518 m root offsets (ASSUMED layout); jettisoned nose-cap opening 2.87 m across, 8.0 m payload-bay envelope at station 8, clearance margin 5.13 m.*


9. **27 Dec 2026 (8:36 PM AEDT) — Provisional Lock: `15°` Symmetric Shallow V-Blade Leading Edge + Unscored `2.0 mm` PTFE Ascent Cover (`0.85 m` End-On Bore, kept as history):**
   - **Leading-edge cutter geometry (LOCKED provisional baseline):** **`15°` symmetric shallow V-blade** (centre tip slicing progressively both ways, `~1.8×` above the `8.5°` steel-on-PTFE cold friction lock angle at `μ = 0.15`), **`114 mm` axial protrusion**, **`1.01 kg` stainless steel per side** (`3 mm × 30 mm` blade strip + `50%`-lightened `2.0 mm` gusset web, `DERIVED`).
   - **Ascent cover (LOCKED provisional baseline):** **Unscored `2.0 mm` PTFE** one-way ascent-only cover over the opposed port and starboard **`0.85 m` circular end-on bores** (`0.567 m²` each; no score line, no UV or 10-year orbital life required, zero hinges, zero door actuators, zero sliding seals), backed directly by the stiffened solar canister nose against Mach `1.1` transonic flutter (`Tsiolkovsky` verification pending).
   - **Break-through force (`DERIVED`, worst-case frozen `-130 °C` `2.0 mm` PTFE, `G_c = 120 kJ/m²`, `μ = 0.15`):** `0.79 kN` progressive V-blade slicing + `0.48 kN` flap fold = **`1.27 kN` total** (`1.24 kN` at `22°`), giving `~20–40×` margin on `25–50 kN` self-locking lead-screw electric linear actuators (or `4–8×` even on a compact `5–10 kN` lead-screw drive).
   - **Brand names:** zero third-party supplier brand names.

10. **Blade plate thickness & cutting edge lock (27 Dec 2026, 8:39 PM AEDT):** Locked both the unscored flush ascent cover at **2.0 mm PTFE** (`169.4 °C` hot-wall / `203.7 °C` cold-wall peak ascent surface temperature, well below `260 °C` service and `327 °C` melt; `0.98 kN` (`984 N`) worst-case `-130 °C` slice + flap-fold break-through force from Tsiolkovsky's `leadscrew_punchbar_results.json`) and the **15° symmetric shallow V-blade leading edge** at **2.0 mm stainless steel plate with a ground bevelled cutting edge** (`114 mm` axial protrusion across the `0.85 m` bore, `~1.05 kg` per side). Backing canister nose seats tightly near the `0.85 m` bore perimeter to prevent transonic panel flutter on the `2.0 mm` PTFE cover.

11. **Baseline update — Pre-scored `2.0 mm` flush PTFE ascent cover + non-blade spanning angled pusher (28 Dec 2026, 9:50 AM AEDT; supersedes items 9–10 unscored cover and sharp V-blade):**
   - **Ascent cover (LOCKED provisional baseline):** Flush **`2.0 mm` pre-scored PTFE** ascent cover with **scored weak lines** for predictable tear into **retained petals** (zero loose debris) over both opposed port and starboard `0.85 m` circular end-on bores (`0.567 m²` each), matching proven aerospace fly-through diaphragm heritage.
   - **Deployment pusher (supersedes sharp V-blade):** Non-blade **spanning member angled slightly from one side of the `0.85 m` bore to the other** (membrane push-through only — zero sharp blade or guillotine geometry), seated completely inside/behind the flush PTFE skin during ascent (fixing the image 2 protrusion error), driven straight out linearly by the twin self-locking lead-screw electric linear actuators (zero pneumatics, zero hinges).
   - **In-flight verification:** Tsiolkovsky producing several spanning angled pusher variations (exact angle, cross-section, score-ligament survival, `-130 °C` break-through force, mass); Allen updating the ascent thermal (`169–204 °C`) and `-130 °C` rupture probability assessment for the pre-scored `2.0 mm` PTFE cover; Bonestell queued to redo image 2 cleanly and render the push-through deployment animation once Craig Hoenderop selects a variation.

12. **Baseline lock — Blade & spanning bar dropped; blunt gently tapered actuator head on pre-scored `2.0 mm` flush PTFE (28 Dec 2026, 9:51 AM AEDT; supersedes item 9–11 blade and spanning-bar concepts):**
   - **Blade & spanning bar removed:** All sharp V-blade and spanning angled pusher-bar hardware is deleted from the Ship Station Orbital Depot Rev 1.5 baseline.
   - **Locked actuator nose geometry:** Simple **blunt actuator head with a gentle slight taper / slightly pointed tip** (not a blade — just a gentle taper to give a focused push that initiates the tear at the score-line intersection of the pre-scored `2.0 mm` flush PTFE ascent cover and folds the retained petals outward), seated completely inside/behind the flush PTFE skin during ascent (fixing the image 2 protrusion error).
   - **In-flight updates:** Tsiolkovsky sizing gentle-taper blunt actuator head variations against the pre-scored `2.0 mm` flush PTFE cover (`0.85 m` bore, twin self-locking lead-screw electric linear actuators, `-130 °C` deployment); Allen updating thermal (`169–204 °C` ascent) and `-130 °C` blunt-contact rupture probability assessment; Bonestell queued to redo image 2 and render the blunt push-through deployment animation once Craig Hoenderop picks a head profile.

13. **Baseline change — PTFE membrane abandoned; round `304L` stainless steel pop-off / flush cover (28 Dec 2026, 9:53 AM AEDT; supersedes items 9–12 PTFE membrane, scoring, blade, and tapered punch-through concepts):**
   - **PTFE membrane deleted:** All polymer/PTFE membrane covers, score lines, blades, spanning bars, and tapered tear-initiation heads are abandoned after Allen's thermal/cryogenic audit flagged PTFE's `8–10×` hot-to-cold strength swing, hot softening/sag, cold-flow clamp pull-out, and cold petal stiffness.
   - **New baseline interface:** Simple **round `304L` stainless steel flush cover** over both opposed port and starboard `0.85 m` circular end-on bores (`0.567 m²` each), releasing cleanly when the straight-out linear deployment actuator pushes (zero polymer membrane, zero tearing, matched `304L`-to-`304L` CTE).
   - **In-flight verification:** Tsiolkovsky sizing the mechanical release concept (comparing flush `2.0 mm` `304L` canister-nose faceplate with internal labyrinth lip — zero release hardware, zero LEO debris — vs captive hinged/latched pop-open vs frangible-fastener release, with exact force and mass); Allen verifying ascent thermal (`169–204 °C` peak) and `-130 °C` cold-deployment thermal/clearance behavior; 42 logging the baseline pivot; Bonestell queued for clean stainless-cover visuals and deployment animation once the release concept is picked.

14. **Baseline refinement — Hinged round `304L` stainless cover + locking/sealing round actuator body (28 Dec 2026, 9:54 AM AEDT; supersedes items 9–13 PTFE membrane and pop-off cover concepts):**
   - **Deployment cover:** **Hinged round `304L` stainless steel cover** over both opposed port and starboard `0.85 m` circular end-on bores (`0.567 m²` each), swinging open outward like a door/window when pushed by the straight-out linear deployment actuator (zero orbital debris, zero polymer membrane, zero tearing).
   - **Post-deployment lock & seal:** The **round body of the actuator head seats directly into the open `0.85 m` circular bore, locks mechanically, and seals the opening in place**, restoring the closed bay thermal/radiation enclosure once deployed.
   - **In-flight verification:** Tsiolkovsky sizing hinge mechanism (anti-galling `-130 °C` cold-deployment clearance), opening swing & hold-open, locking mechanism, seal concept, and total mass across `169–204 °C` ascent and `-130 °C` orbital deployment; Allen verifying thermal performance of the hinged `304L` cover and sealed actuator-body interface; 42 logging the new baseline; Bonestell queued for updated visuals and deployment animation once geometry is finalized.

15. **Baseline refinement — Porthole-hinged `304L` cover opened by canister clamp-free round nose ball; canister body plugs the `0.85 m` bore (28 Dec 2026, 9:55 AM AEDT; clarifies item 14):**
   - **Sequence:** (1) Round `0.85 m` hull bore is covered on ascent by a **porthole-style hinged round `304L` stainless steel cover**; (2) as the solar canister slides straight out linearly, the **big round clamp-free ball on the canister nose** pushes the hinged porthole cover open outward on its hinge (zero separate door actuator, zero membrane, zero blade, zero FOD); (3) the **round body of the canister itself occupies and roughly plugs the `0.85 m` bore** (not airtight — clean mechanical/thermal close-out fit; no separate sealing actuator head required) and stays seated there.
   - **In-flight verification:** Tsiolkovsky sizing porthole hinge geometry (anti-galling `-130 °C`), swing clearance, canister-body-to-bore close-out gap/baffle, retention stop, and mass; Allen assessing thermal performance of the hinged porthole cover and the canister-body-to-hull interface across `169–204 °C` ascent and `-130 °C` deployment; 42 logging the refinement; Bonestell updated for future visuals/animation.

16. **Baseline addition — Captive frangible snap-lock on hinged `304L` porthole cover (28 Dec 2026, 9:55 AM AEDT):**
   - **Purely load-triggered release (zero pressure/pyro/separate command trigger):** Replaces any conventional mechanical latch with a **captive load-triggered frangible shear element** opposite the porthole hinge. Its fracture threshold is sized cleanly **above** all ascent loads (Max-Q aero/vented `ΔP`, launch vibration, `169–204 °C` thermal) and cleanly **below** the straight-out linear push force of the twin lead-screw deployment actuators at `-130 °C` (zero separate latch actuator, zero latch electronics, both fractured halves mechanically captured for zero LEO debris).
   - **In-flight verification:** Tsiolkovsky sizing frangible lock material, snap force (`169–204 °C` ascent hold vs `-130 °C` deployment break), and captive debris containment; Allen running thermal/structural check on the frangible lock across `169–204 °C` to `-130 °C`; 42 logging the update.

17. **Baseline specification — Linear bearing track underneath solar canister (28 Dec 2026, 9:56 AM AEDT):**
   - **Slide mechanism:** The solar canister translates straight out through each `0.85 m` bore on a **linear bearing track underneath** (correcting generic "guide rail" wording).
   - **In-flight verification:** Tsiolkovsky sizing space-rated linear bearing type (dry-lubed / ceramic-hybrid for `-130 °C` vacuum deployment and `169–204 °C` ascent survival, zero wet grease), load rating, and mass; 42 logging the baseline terminology.

18. **Mandatory design check — Solar-array protection during push-through deployment (28 Dec 2026, 9:57 AM AEDT):**
   - **Requirement:** The linear lead-screw push force, frangible pin snap impulse, porthole cover swing, and canister motion must **never load, snag, or damage the stowed or deploying solar arrays**.
   - **In-flight verification:** Tsiolkovsky verifying (1) structural load-path isolation through the rigid outer canister shell and nose ball only (zero force into the stowed array rolls), (2) pin-snap shock/rebound isolation, (3) positive clearance from the open porthole door, bore lip, and captive frangible pin clevis, and (4) any protective shroud/guard needed; 42 logging this as a mandatory Rev 1.5 gate.

19. **Locked baseline added to the paper — §3.7.11 hinged 304L porthole cover, flat end bulkhead, under-bedplate drive, and Option 1 aft-end 90° gate swing (28 Dec 2026, 12:04 PM AEDT; supersedes items 9–18 where they differ):**
   - **Bay and cover:** solid integral `8.0 m` ID / `9.0 m` OD `304L` payload bay, two opposed port/starboard `Ø0.850 m` circular bores; flush `2.0 mm` `304L` round cover (`Ø0.844 m`, `3.0 mm` seam, `0 mm` ascent protrusion, `6` inner radial ribs).
   - **Hinge:** single locked orientation BOTTOM / AFT (`−Z`, `Z = −425 mm`) 4-bar lifting goose-neck (`23.0 mm` hull clearance at `120°`), locked open at `120°` by a passive one-way tangential `86°` nitrided `17-4PH` ratchet pawl + `C63000` sector + `120°` hard stop; captive frangible double-shear snap-lock at TOP / FORWARD (`+Z`, `Z = +425 mm`), zero FOD.
   - **Flat end bulkhead:** hemispherical nose dome deleted (`−0.30 m`, `−11.0 kg/side`, `−22.0 kg` total); plain flat end bulkhead + outboard drum bearing + `Ø60 mm` contact roller (`60 mm` proud) at `Z = +325 mm`.
   - **Drive:** single fixed-length rotating `3.90 m` `Tr48×8` lead screw between dual `4.05 m` `25 mm` profiled rails (`±275 mm`, `4` flanged `Si₃N₄` ceramic-hybrid carriages on `0.80 m` tail-sled), traveling `C63000` nut, dual-winding BLDC + `50:1` gearbox under the bedplate (`Z = −555 mm`), `1:1` spur pair, thin white `Ø0.820 m` `304L` flush aft flange (`15 mm` radial gap, zero labyrinth, zero `Z = 0` pushrod).
   - **Option 1 aft-end `90°` gate swing:** `3.20 m` `Ø0.720 m` C-cradle pivots at `(X = 0, |Y| = 5.000 m, Z = 0)` on a `0.50 m` gusseted stub mast (`140.0 mm` min hull clearance, `≥ 95 mm` over the open aft cover), swings toward `+X` windward, `−X` leeward docking corridor `100%` clear; `3.1 × 19.4 m` blanket unrolls radially (`|Y| = 5.36 → 24.76 m`, cells `+Z`); twin `UNS N07718` torsion springs + eddy-current damper (`~19.6 s`) + dual-pawl ratchet (`+12 to +18 kg` total vs midpoint pivot; `−4 to −10 kg` net with dome deleted).
   - **Open:** Allen `3.26 kN` vs Tsiolkovsky `6.45 kN` ascent pin load — OPEN (§8.6 item 14).
   - **Figures:** three locked 28 Dec 2026 renders embedded in the Figures section (Figures 4–6).

---

## Figures — Ship Station Orbital Depot Rev 1.5, 28 Dec 2026 porthole and outboard solar canister (deterministic Blender `bpy`)

**Rev 1.5 figure note (28 Dec 2026).** The three locked 28 Dec 2026 renders below are embedded in chronological order as Figures 4, 5 and 6, after the three Rev 1.4 history sheets. They show the §3.7.11 baseline. Each is 2560 × 1440 px, carries **CONCEPT — not SpaceX hardware** only, and carries no personal name.

| Order | Figure | File |
|---|---|---|
| 4 | Porthole cover closed, ascent configuration | `renders/ship-station-rev15/04_ship_station_rev15_porthole_closed_ascent.png` |
| 5 | Porthole deployment sequence | `renders/ship-station-rev15/05_ship_station_rev15_porthole_deployment_sequence.png` |
| 6 | Fully deployed outboard solar canister section, Option 1 aft-end 90° gate swing | `renders/ship-station-rev15/06_ship_station_rev15_canister_deployed_solar_extended_section.png` |
| 7 | On-orbit hero view | `renders/ship-station-rev15/07_ship_station_rev15_hero_orbit.png` |

### 4 — Rev 1.5, 28 Dec 2026: Porthole cover closed, ascent configuration

![Figure 4 — Ship Station Orbital Depot Rev 1.5, porthole cover closed, ascent configuration (28 Dec 2026)](renders/ship-station-rev15/04_ship_station_rev15_porthole_closed_ascent.png)

*Figure 4. Internal cutaway of the stowed solar canister behind the closed porthole, exterior view of the flush closed cover, captive frangible snap-lock detail, and drive-under-bedplate detail. Flush `2.0 mm` `304L` cover `Ø0.844 m` in the `Ø0.850 m` bore, `3.0 mm` seam, `0 mm` external protrusion; `6` radial ribs on the inner face; snap-lock at TOP / FORWARD (`+Z`, `Z = +425 mm`); hinge + ratchet pocket at BOTTOM / AFT (`−Z`, `Z = −425 mm`); `3.20 m` `Ø0.720 m` D-section C-cradle; flat end bulkhead + drum bearing, no dome, `Ø60 mm` bulkhead roller; fixed `3.90 m` `Tr48×8` lead screw; BLDC motor + `50:1` gearbox under the bedplate (`Z = −555 mm`), `1:1` spur pair. Both snap-lock halves stay captive after the snap: zero FOD.*

### 5 — Rev 1.5, 28 Dec 2026: Porthole deployment sequence

![Figure 5 — Ship Station Orbital Depot Rev 1.5, porthole deployment sequence (28 Dec 2026)](renders/ship-station-rev15/05_ship_station_rev15_porthole_deployment_sequence.png)

*Figure 5. Three stages: (1) stowed / break-out, (2) porthole open, mid-stroke, (3) `3.20 m` C-cradle fully outboard. The fixed `3.90 m` `Tr48×8` screw rotates in place and the traveling `C63000` nut drives the canister outboard; the cover opens to `~120°` on the aft (`−Z`) hinge with `23 mm` clearance to the hull skin; all `4` carriages stay on the inboard rails; captive pin halves trapped, zero FOD. Detail views show the snapped pin and the flush aft flange with the `15 mm` bore gap, no labyrinth plug.*

### 6 — Rev 1.5, 28 Dec 2026: Fully deployed outboard solar canister section (Option 1 aft-end 90° gate swing)

![Figure 6 — Ship Station Orbital Depot Rev 1.5, fully deployed outboard solar canister section, Option 1 aft-end 90° gate swing (28 Dec 2026)](renders/ship-station-rev15/06_ship_station_rev15_canister_deployed_solar_extended_section.png)

*Figure 6. Main cutaway and plan of the end-pivoted `90°` gate swing. End pivot on the `X = 0` centreline at `|Y| = 5.000 m`, `0.50 m` stub mast, `Ø35 mm` clevis, twin springs, damper and dual-pawl lock; cradle `X = 0` to `+3.20 m` along `|Y| = 5.000 m`, `140 mm` hull clearance, `+X` windward swing; `−X` leeward docking corridor clear; cover open `120°`, hinged BOTTOM / AFT (`−Z`); outboard `3.1 × 19.4 m` blanket radial `±Y`, `X = +0.05` to `+3.15 m`, cells facing `+Z` (Nose-to-Sun); flat end bulkhead + drum bearing, free tip `X = +3.20 m`, roller `Ø60 mm` at `Z = +325 mm`, no dome; `0.80 m` tail-sled on the two `25 mm` rails; fixed `3.90 m` `Tr48×8` screw, traveling `C63000` nut, zero `Z = 0` pushrod; bore section shows the `15 mm` gap at the `Ø0.820 m` aft flange.*

### 7 — Rev 1.5, 28 Dec 2026: On-orbit hero view

*Added after Figure 6 in chronological order on Craig Hoenderop's approval (28 Dec 2026); hero still rendered 1:32 PM AEDT, after Figures 4–6. `1920 × 1080` px, the still itself carries **CONCEPT — not SpaceX hardware** only, with no personal name on the image.*

![Figure 7 — Ship Station Orbital Depot Rev 1.5, on-orbit hero view (28 Dec 2026)](renders/ship-station-rev15/07_ship_station_rev15_hero_orbit.png)

*Figure 7. On-orbit hero view of the Ship Station — Orbital Depot Rev 1.5: flapless twin-skin orbital depot, `9.0 m × 52.1 m`, solid nose cone, zero flaps and zero tiles. Twin `±Y` `Ø850 mm` portholes and `2` solar wings (`3.1 × 19.4 m`, `56 kW` BOL) deployed from the portholes; white beaded twin-skin barrel (`25.6 m`) over `30`-layer MLI; flush `4.60 m` `360°` radiator band (`130.1 m²`); external downcomers (downrunners); internal `3 + 2 × 1 kW` compressors (no external ORU pods); docking connection points and quick disconnect (QD); flapless aft skirt. Added mass `7.40 t` nominal (`7.91 t` conservative); heat leak `2.30 kW`; power `56 kW` BOL (`2` wings); radiator `130.1 m²`. **CONCEPT — not SpaceX hardware**.*
