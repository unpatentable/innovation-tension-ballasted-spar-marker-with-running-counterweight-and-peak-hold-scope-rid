# Tension-Ballasted Spar Marker with Running Counterweight and Peak-Hold Scope Riders

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Transportation & Mobility](https://unpatentable.org/innovation/?domain=transportation-mobility)
**Subdomain:** [Maritime Navigation](https://unpatentable.org/innovation/?domain=transportation-mobility&subdomain=maritime-navigation)

---

### Why We Invented This Technology
The friction is static fishing gear (pot, trap and net markers) that small-boat skippers cannot see. Markers are often dark jugs or half-submerged floats with slack floating line, invisible at night, in glare or chop, and absent from charts and radar. Skippers must post a lookout and weave or slow through gear fields, and still foul propellers. The people who suffer are recreational boaters, small ferry and workboat crews, and the fishers themselves, who lose gear and catch when a line is cut. That is plausibly millions of small-craft operators and tens of millions of small-scale fishers worldwide (my estimate, not a sourced figure). The search turned up only UK evidence: about 1,400 RNLI entanglement call-outs since 2017, 295 fouled-propeller incidents in one year, and roughly 150 static-gear incidents a year drawing a Coastguard response, with under-reporting likely because most skippers clear snags themselves. This is not a billion-person problem. Usually it costs minutes of vigilance and detour per coastal passage, but occasionally it disables a vessel on a lee shore, puts a swimmer over the side with a knife, or launches a lifeboat. If nothing changes, the rescues, lost gear and ghost-fishing debris continue. Marking rules exist but compliance is low, because a compliant marker costs more and takes more effort than a recycled jug.

### The Innovation
## Abstract
This is a fishing-gear marker built from a pole, a discarded jug, a sand-filled bottle and the fisher's existing line. The buoy line is rove through a smooth fairlead at the pole's foot, about 2 m below the surface, and ends in the hanging sand bottle. That weight acts as a constant-tension regulator: slack is drawn down and stored below the foot, never at the surface. The same tension is the spar's only ballast, holding a mast and top mark upright. Two friction riders record each soak's maximum pay-out and take-up, giving the fisher an error signal that converges line length to the site. Purchased material cost can be zero.

## Background & Prior Work
Tidal slack in buoy lines has been addressed in several ways:
- **Fixed sinkers:** a sinking weight hung partway along the cable (US 3,695,207).
- **Riding weights:** a weighted frame riding the anchor cable (US 3,775,787).
- **Reels:** spring or motor reels inside the buoy (US 4,808,133; US 5,803,780; US 2014/0162509).
- **Informal practice:** a sailing-forum post describes an anchor marker whose light line runs freely through the buoy to a tail weight.
- **Dan buoys:** an EU study of gear-marker buoys (FISH/2007/03 Lot 3) documents fixed stability weights at the mast foot.

Yachting associations have long advised weighting pot lines (recalled, not searched).

None of these, as found, combines the four features proposed here. They do not make the running weight the spar's sole ballast, or place the fairlead at a depth chosen to exceed small-craft draught. They do not size the weight against fairlead friction and waterplane, or add a recording element for tuning scope. Reels cost more than a jug, and fixed sinkers leave buoyant slack below the sinker free to arch upward.

## Competitive Landscape & Strategic Edge
Existing options fall into three groups:
- **Commercial dan buoys** use fixed ballast, flags, reflectors and lights, and are priced for commercial fleets.
- **On-demand ("ropeless") gear** removes the line but relies on acoustic releases far beyond subsistence budgets.
- **Vessel-side rope cutters** protect the yacht by destroying the fisher's gear.

The blind spot is that slack control, uprightness and visibility are treated as separate purchases, each a cost to a fisher who gains little from it. Here one hanging weight does the first two jobs. Because it bounds the downward pull, a single waste jug can carry a tall mast. The fisher's own gain is fewer cut-off markers and a marker he can find at dusk.

## Core Concept
**Parts (all existing).**
1. **Pole:** 3.2–4.0 m long, 25–40 mm diameter (bamboo, sapling or PVC conduit).
2. **Float:** one sealed jug of at least 5 L, lashed so the design waterline crosses its mid-height. This leaves 1.0–1.3 m of mast above water and puts the foot at depth d = 2.0–2.5 m.
3. **Foot fairlead:** a smooth ring with bend radius ≥12 mm, such as a PET bottle neck or cut jug handle, lashed to the foot.
4. **Counterweight:** a 1.5 L PET bottle packed with wet sand, or a stone of about 2.4 kg. Either gives a submerged weight W ≈ 14 N (estimate, assuming 2.0 kg/L sand and 2.6 kg/L stone).
5. **Line:** the fisher's own line, rove from the pot up through the fairlead and down to the counterweight. A stopper knot sits above the weight, and spare line is coiled on it.
6. **Riders:** two friction collars on the line.
7. **Top mark.**

**Inner loop: constant-tension regulator.** Let L = L1 + L2, where L1 = (H − d)/cos θ is the pot-to-foot run and L2 is the tail. H is water depth, sin θ = D/T, and D is current drag. Because the weight hangs freely, pot-side tension T stays near W at any depth.
- A falling tide lowers T, so the weight descends and L2 grows.
- A rising tide or current raises T, so the tail pays out.

Slack is the error and tail length is the actuator, which makes this a negative feedback loop. Fairlead friction adds a dead band by the capstan relation: the line moves only when T leaves the interval W·e^(−μπ) to W·e^(+μπ). At μ = 0.15 this is 0.62W to 1.60W; μ must be measured per material pair. Slack line has T ≈ 0, so take-up always occurs.

**Tension as ballast.** The foot load is F = W + T, or 23–37 N for W = 14 N. It acts about 2.1 m below the centre of buoyancy, giving a righting stiffness F·ℓ of roughly 49–78 N·m/rad. An estimated 10 N·m wind moment on mast and top mark at 15 m/s therefore tilts the spar about 12°. No fixed ballast is needed.

Because F is bounded, one 5 L jug (about 50 N gross) carries it with roughly 13 N reserve (estimate for a bamboo pole). Draught wanders only ΔF/(ρ·g·A_wp) ≈ 14 N ÷ 302 N/m ≈ 5 cm across the dead band, for a waterplane area A_wp ≈ 0.03 m².

All cordage begins at depth d. In the top 2 m a hull or propeller meets only a rigid pole and a jug, which cannot wrap a shaft. If the spar is pushed under, the weight descends twice as far as the foot, both lines stay taut, and the spar returns when released.

**Operating envelope.**
- **Pay-out reserve at high water:** L ≥ s(H_HW − d), where s = 1/cos θ_max ≈ 1.15.
- **No grounding of the weight at low water:** L2 < H_LW − d, which is equivalent to L < 2(H_LW − d).
- **Combined depth limit:** H_LW ≥ d + sR/(2 − s) ≈ d + 1.35R, where R is tidal range.
- **Bight rig for shallower sets:** make the tail end fast to the foot and hang a weight of 2W in the bight on its own ring. Travel halves and the limit becomes H_LW ≥ d + sR/(3 − s) ≈ d + 0.62R.
- **Current:** D ≈ ½ρ·C_d·A·v² ≈ 44v² N for about 0.086 m² of frontal area, so regulation holds to roughly 0.57 m/s. Faster streams run the tail to the stopper, and the marker then behaves as an ordinary fixed-scope buoy, which the stream itself keeps taut.
- **Waves:** the weight moves twice the heave, so the tail stays taut while 2aω² < g(1 − ρ_w/ρ_weight), about 4–6 m/s² before added mass. Here a is wave amplitude and ω is angular frequency.

**Outer loop: adaptive learning.** The riders are collars too large to pass the fairlead, such as a constrictor-hitched twine or a 20 mm band of inner-tube rubber. They are tightened to slide at 0.5–2 N, which is far above water drag but below the roughly 5 N friction margin.

At each set, one rider is slid against the fairlead on the tail side and one on the pot side. Pay-out pushes the tail rider toward the weight, and take-up pushes the other toward the pot. The riders therefore act as a peak-hold memory. Before hauling the pot, the fisher reads two distances:
- **r**, from the tail rider to the stopper, is the unused pay-out reserve.
- **E**, the spacing between riders, is the total excursion from tide, current and waves.

The maximum tail length is L2_max = r + E. The update rules are:
1. Set E* ← max(E*, 1.1E) over one spring–neap fortnight and record it as a whipping (the "E-mark") on the tail. At later sets, shift the weight's hitch so the tail equals E* + 0.5 m, whatever the tide phase.
2. If r = 0, the stopper was reached and the error is censored, so add 1 m.
3. If L2_max ≥ 0.45L, the weight probably grounded, since grounding occurs when L2 = L1 = L/2. Shorten the line or use the bight rig.
4. If E is far below the known range, the regulator stalled. Renew the fairlead or raise W by 25%.
5. After two spring-tide soaks without corrections, freeze E* and copy it to all gear on that ground.

**Top mark and optional embodiments.** The top mark is auxiliary and follows known practice:
- A black flag of sheet plastic gives a silhouette in glare.
- Metallised snack-wrapper film on three interlocked flat 0.15 m panels forms an octahedral corner cluster. Its ideal peak radar cross-section is 4πa⁴/(3λ²) ≈ 2 m² at λ = 3.2 cm, which is an upper bound.
- Retroreflective strips from discarded hi-vis clothing can be added where available.

Two options trade simplicity for less fairlead wear:
- **Option A:** a clothesline pulley as fairlead narrows the dead band and reduces chafe.
- **Option B:** a slender-waterplane version submerges the jug, trims it with water, and leaves only a 1 L bottle collar (A_wp ≈ 45 cm²) at the waterline. The line then stays still for wave amplitudes up to W(1 − e^(−μπ))/(ρ·g·A_wp) ≈ 0.12 m, against about 0.02 m for the primary. The price is about 0.3 m of draught wander, low reserve buoyancy and possible heave resonance near 3 s, so it stays optional.

## Physics & Logical Feasibility
The device is passive. Tide, current and gravity do all the work, and every claim reduces to statics: Archimedes buoyancy, the Euler–Eytelwein capstan relation and a 2:1 movable-pulley kinematic. All figures above are calculations from stated assumptions, not test results.

The critical assumptions are:
- **Friction:** μ between wet rope and fairlead lies in roughly 0.1–0.25. A higher μ widens the dead band but cannot prevent slack take-up.
- **Twist:** the two parallel lines must not twist-lock. A loose twist bends each rope only about 0.16 rad per turn (helix radius 4 mm, pitch 1 m), adding about 3% friction per turn at μ = 0.2 (estimate). The hanging weight tends to unwind twist.
- **Radar reflection:** the metallised film must reflect at X-band. Its sheet resistance is of order 1 Ω per square, far below the 377 Ω of free space (estimate).
- **Depth and current:** the site must satisfy the depth and current inequalities above.

## Implementation Readiness & Key Constraints
Every part exists today. A roughly $45k programme (estimate) over 9–12 months would cover:
- **Bench and tank tests (~$7k):** friction and wear of rope against PET, HDPE and pulley fairleads.
- **Field trial (~$16k):** 60 units at three sites for three months with low-cost pressure and tilt loggers, comparing rider readings against logged tide.
- **Strike trials (~$9k):** towed markers passed under outboard and sailing hulls to observe foot depth during run-over.
- **Open documentation (~$8k):** a pictorial build guide, sizing calculator and translations.
- **Contingency (~$5k).**

The key challenges are fairlead wear life, rider slip force after biofouling, carrying 3.5 m poles in small canoes (a two-piece lashed pole helps) and compatibility with mechanical haulers.

## Utility & Purpose
For skippers, the marker removes floating slack, which is the main fouling mechanism. It places all rope below typical small-craft draught and raises a mark about 1.2 m above the surface, so it is seen earlier by eye, torch and radar. A strike meets a pole rather than a line.

For fishers, it reduces markers cut off by propellers and makes gear easier to find and gaff. It needs only waste materials.

For rescue services, it should mean fewer disabled-vessel call-outs. It reduces the vigilance burden but does not abolish it, since a pole can still be hit and benefits scale with adoption.

## Potential Applications & Impact
The same rig suits several other uses:
- aquaculture and net-end markers
- mooring pick-up buoys
- anchor trip-line floats
- swim-zone and racing marks in tidal water
- temporary scientific moorings

The rider pair is also a zero-cost max–min recorder of local tide-plus-current excursion, usable for community hydrography where no gauge exists.

More broadly, gear-marking rules could move from prescribing hardware (flags, lights) to a performance requirement: no cordage above a stated depth at any tide. Any fisher could then meet it without purchase. Less lost gear also means less ghost fishing and plastic debris.

## Market/Adoption Feasibility (If Applicable)
Material cost is zero where a pole and waste containers exist, and an estimated $1–3 where conduit or a pulley is bought. Build time is under an hour with a knife and cord.

The likely adoption channels are fisheries cooperatives, harbour authorities, and yacht clubs or lifeboat charities sponsoring build days. The benefiting skippers have an incentive to fund the fishers' time.

The barriers are habit, the awkwardness of long poles on small boats and the wish for floating line to gaff. The pole itself replaces that function as a handle. No enabling technology is awaited.

## Risk & Counterarguments
- **Fairlead chafe:** in the primary version the line slides in most waves, so chafe is the main failure mode. The fairlead is treated as a replaceable wear part.
- **Low reserve buoyancy:** reserve is lower than a bare jug's, so in tide races the marker may be pulled under. A larger float and weight are needed there.
- **Run-over geometry:** a hull forcing the pole flat could bring the foot closer to the propeller. Strike behaviour is unproven.
- **Impact:** a rigid pole struck at planing speed may itself cause damage, so a thin flexible mast is advisable.
- **Snagging:** the weight may snag the pot in shallow sets.
- **Regulation and wildlife:** local gear-marking rules vary. The vertical line remains, so marine-mammal entanglement risk is unchanged.

## Open Questions & Future Research Directions
- **Wear:** what are the measured μ and wear rates for common rope and fairlead pairs, and which waste item makes the best fairlead?
- **Foot depth:** how deep must the foot be for different craft classes, and how does the spar behave in real run-overs?
- **Riders:** do they stay accurate after weeks of fouling?
- **Twist:** how often does twist accumulate in eddies?
- **Bottom-located regulator:** a variant would run the line through a ring on the pot to a subsurface float. Does it avoid twin lines near the foot, given that air-filled bottles compress at depth?
- **Learning rule:** can the E-mark procedure be simplified to a single knot convention teachable without literacy?

## Novelty Threshold Justification
**Medium Novelty.** Running or riding counterweights that store tidal slack are prior art for mooring and marker buoys ([US 3,775,787](https://patents.google.com/patent/US3775787); [US 3,695,207](https://patents.google.com/patent/US3695207); forum practice), and fixed foot weights for dan buoys are documented in the EU study. The concept is therefore narrowed to four elements not found in three searches:
1. The running counterweight's tension is the spar's sole ballast, with the fairlead at a foot depth set by vessel draught.
2. Weight, friction dead band and waterplane are sized by explicit rules.
3. Peak-hold riders provide an error-driven scope-learning procedure, including the L/2 grounding test.
4. The whole is realised in waste materials.

Three searches cannot prove absence.

## References & Prior Art Checks
- [US 3,775,787, Buoy mooring device](https://patents.google.com/patent/US3775787)
- [US 3,695,207, Anchorage for a boat dock, buoy or the like](https://patents.google.com/patent/US3695207)
- [US 4,808,133, Marker buoy with self retracting line](https://patents.google.com/patent/US4808133A/en)
- [US 5,803,780, Marker buoy with self-adjusting integral reel](https://patents.justia.com/patent/5803780)
- [US 2014/0162509, Marker Buoy](https://patents.google.com/patent/US20140162509)
- [US 10,207,773, Buoy system](https://patents.justia.com/patent/10207773)
- [EU FISH/2007/03 Lot 3, marker buoy techniques](https://maritime-forum.ec.europa.eu/document/download/5b912037-c243-434e-9d00-1c47dcfc1185_en?filename=marker_buoy_techniques_en.pdf)
- [Sailboat Owners forum, anchor marker float](https://forums.sailboatowners.com/threads/anchor-marker-float-do-you-use-one.83923/)
- Euler–Eytelwein capstan equation and the trihedral radar cross-section formula (standard textbook results, from recall).

**Prior art searched:**
1. "pot buoy line running counterweight through ring takes up slack tide self-adjusting fishing gear marker patent". Used US 10,207,773, US 5,803,780 and US 2014/0162509. No direct hit.
2. "self-adjusting buoy counterweight anchor line passes through buoy tube fluctuating water level tide compensating patent". Used US 3,775,787, US 3,695,207 and US 4,808,133.
3. "dan buoy spar pole fishing gear marker line rove through eye at foot sliding counterweight acts as ballast keeps buoy line taut no floating slack propeller entanglement". Used the EU FISH/2007/03 study and the Sailboat Owners forum thread. No direct hit.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/tension-ballasted-spar-marker-with-running-counterweight-and-peak-hold-scope-riders)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-tension-ballasted-spar-marker-with-running-counterweight-and-peak-hold-scope-riders)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-tension-ballasted-spar-marker-with-running-counterweight-and-peak-hold-scope-riders)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Tension-Ballasted-Spar-Marker-with-Running-Counterweight-and-Peak-Hold-Scope-Riders.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Tension-Ballasted-Spar-Marker-with-Running-Counterweight-and-Peak-Hold.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Tension-Ballasted-Spar-Marker-with-Running-Counterweight-and-Peak-Ho.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/_G6HFr1ZUnsIJ6BM3hK-MB1ZNVQ8SEeLYXlje_OSuFI)
- [View Implementation Guide on Arweave](https://arweave.net/slnThyHislnBhsZQ4kbogFc9dBZbgWkNrLDxV0iHPCM)

**Suggested Citation:**
> Unpatentable.org (2026). *Tension-Ballasted Spar Marker with Running Counterweight and Peak-Hold Scope Riders.* Defensive Publication Series.
> https://unpatentable.org/innovation/tension-ballasted-spar-marker-with-running-counterweight-and-peak-hold-scope-riders

---

```json
{
  "domain": "Transportation & Mobility",
  "subdomain": "Maritime Navigation",
  "published": "2026-12-03",
  "arweave_main_tx": "_G6HFr1ZUnsIJ6BM3hK-MB1ZNVQ8SEeLYXlje_OSuFI",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "slnThyHislnBhsZQ4kbogFc9dBZbgWkNrLDxV0iHPCM",
  "value_unlocked": "$2.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
