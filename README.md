# Paired Manganese Electrodes That Shuttle Protons and Sodium to Make Lime Without a Kiln

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Energy & Environmental Technologies](https://unpatentable.org/innovation/?domain=energy-environmental-technologies)
**Subdomain:** [Carbon Capture & Utilization](https://unpatentable.org/innovation/?domain=energy-environmental-technologies&subdomain=carbon-capture-utilization)

---

### Why We Invented This Technology
Docket: open problem #12305 from the problem list (no invention yet). Multi sibling 2/3.

### The Innovation
## Abstract
Two battery-type manganese oxide electrodes replace the kiln. In limestone slurry, one releases protons while the other absorbs sodium; the limestone dissolves and gives off nearly pure CO2. The liquid is then swapped and the current reversed. The first electrode takes protons back, the second returns sodium, and calcium precipitates as Ca(OH)2. The cell needs no membrane and generates no hydrogen, and each acid step dissolves scale left by the previous alkaline step. Estimated electricity use is 0.85 MWh per tonne CaO-equivalent as hydrate, slightly below the heat floor of calcination. A convex network-flow controller schedules charge, brine and solids against power price. The main unproven requirement is about 10,000 electrode cycles.

## Background & Prior Work
Leilac heats limestone indirectly and captures the process CO2; SaltX uses electric plasma. Both still supply the full calcination enthalpy at high temperature. Electrochemical alternatives usually split water: [WO2022216741A1](https://patents.google.com/patent/WO2022216741A1/en?oq=wo2022%2F216741a1) uses electrolysis pH gradients, and [CA3210986A1](https://patents.google.com/patent/CA3210986A1/en) leaches calcium with acid and precipitates Ca(OH)2 with base. Stanford's [membrane-free acid/base work](https://kananlab.stanford.edu/wp-content/uploads/2025/10/2023_Membrane_Free_ChemRxiv.pdf) lists Ca(OH)2 as an application.

Separately, [MnO2 proton electrodes](https://www.cell.com/cell-reports-physical-science/fulltext/S2666-3864(20)30023-0) have driven CO2-capture pH swings, and [Na0.44MnO2](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5789859/) has mediated decoupled chlor-alkali. From recall, Kim et al. (2023) used chloride-storing electrodes to acidify and re-alkalize seawater without membranes. This design differs by pairing a proton host with a sodium host, buffering acid with limestone fines inside the channel, and precipitating lime on an electrode that then cleans itself.

## Competitive Landscape & Strategic Edge
Leilac and SaltX compete on delivering heat; water-splitting lime developers compete on membranes, catalysts and gas handling. Both groups treat the limestone reactor and the product precipitator as separate places that must be connected by heat or ion transport. The missed option is to keep the electrodes still and exchange the liquids, so the electrodes themselves carry the acid between steps. This removes the membrane that calcium fouls and the voltage needed to make hydrogen and oxygen. It also accepts quarry fines, which shaft kilns reject because they block gas flow. The trade-off is low current density: electrode area and cycle life, not energy, become the decisive costs.

## Core Concept
**Architecture.** Each undivided cell holds two porous electrodes facing a 3 mm flow channel. Electrode P is electrolytic manganese dioxide (EMD), which exchanges protons. Electrode S is Na0.44MnO2, which exchanges sodium. Both are bound with carbon on graphite or carbon-polymer collectors. Starting composition: 80% oxide, 15% carbon, 5% alkali-resistant binder. Loadings are 60 mg/cm² (P) and 96 mg/cm² (S). Both are cycled shallowly, at about 40 and 25 mAh/g, so each stores 2.4 mAh/cm². At 5 mA/cm² a half-step lasts 29 minutes.

**Chemistry.** The circulating brine is 2 M NaCl, 0.1–0.3 M CaCl2 and 0.15 M acetate buffer at 30–45 °C.

- *Acid step, P charging:*
 - P: 2MnOOH → 2MnO2 + 2H⁺ + 2e⁻
 - S: host + 2Na⁺ + 2e⁻ → Na₂-host
 - Slurry: CaCO3 + 2H⁺ → Ca²⁺ + CO2 + H2O
- *Alkaline step, current reversed:*
 - P: 2MnO2 + 2H2O + 2e⁻ → 2MnOOH + 2OH⁻
 - S: Na₂-host → host + 2Na⁺ + 2e⁻
 - Brine: Ca²⁺ + 2OH⁻ → Ca(OH)2

The acid step replaces two dissolved Na⁺ with one Ca²⁺, and the alkaline step reverses this. One brine therefore serves both steps, with no salt consumed in principle. The net reaction is CaCO3 + H2O → Ca(OH)2 + CO2. If S absorbs some Ca²⁺ instead of Na⁺, charge still balances.

**Voltage.** Under 1 atm CO2, calcite at 0.2 M Ca²⁺ buffers near pH 5.25; portlandite buffers near pH 11.75 (ideal-solution estimates). The 6.5-unit gap sets a reversible round-trip voltage of 0.059 × 6.5 = 0.38 V, matching the reaction's free energy of about 74 kJ/mol. P is expected near 0.70 V (acid) and 0.32 V (alkaline) versus SHE, and S near 0.25 V. This close match keeps the alkaline step near zero volts, so little energy is circulated. Budgeted losses are 0.03 V ohmic, 0.18 V electrode polarization and 0.11 V hysteresis, giving 0.70 V in total. Keep P below 0.90 V versus SHE, which avoids chlorine and limits oxygen evolution.

**Operating cycle.**
1. Circulate slurry containing 50 g/L limestone fines (<100 µm) through the cell and an external dissolver. The fines and acetate consume protons near P. Without a buffer, the estimated surface pH would fall to about 2.5 and manganese would dissolve. Vent the CO2 to drying and compression.
2. Stop at 2.4 mAh/cm², or earlier if P reaches its voltage limit. Drain, then displace residual slurry with clarified brine. Allow 2 minutes per swap.
3. Filter the calcium-rich brine and strip it at 0.1 bar. Unstripped CO2 would re-carbonate about 12% of the product; stripping cuts this to about 1%.
4. Return the brine with 10–20 g/L Ca(OH)2 seed crystals, so precipitation favors the channel over the electrode pores. Reverse the current.
5. Remove Ca(OH)2 in a hydrocyclone and filter press, wash it, and return the calcium-lean brine to step 1.

Even if one step's entire hydroxide lodged inside P, it would fill only about 1.5 µL/cm², roughly 10% of the pore volume. The next acid step dissolves it. Scale therefore appears as a measurable charge loss, not permanent blockage.

**Magnesium.** With dolomitic feed, the alkaline step is split between two tanks. Mg(OH)2 is collected at about pH 9–10, then Ca(OH)2 near pH 11.75. The early magnesium charge needs less voltage. Calcining Mg(OH)2 near 400 °C yields MgO.

**CaO option.** Where CaO is required, hydrate is dehydrated electrically at 500–550 °C. The released steam supplies about 0.3 t/t of cake-drying duty.

**Network-flow control.** The plant is a time-expanded network. Nodes are the charge inventory q of each cell, the two brine tanks and the product silos, repeated every 15 minutes. Arcs are acid charge x, alkaline charge y, brine transfers and storage. For cell *i*:

- Balance: q(i,t+1) = q(i,t) + x(i,t) − y(i,t), with 0 ≤ q ≤ Q(i)
- Cost: Σ p(t)·[Vₐx + V_b·y + R(i)(x² + y²)/Δt] + wear per swap
- Constraints: dissolver, stripper, filter and power capacities; hydrate demand

For a fixed swap schedule this is a convex minimum-cost flow, solvable with piecewise-linear arcs. Swap times come from a rolling search that staggers cells so that similar numbers occupy each step. At the optimum, every unconstrained cell in the same step satisfies I(i) = (λ/p(t) − V)/(2R(i)), where λ is the marginal value of charge in $/Ah. Aging, high-resistance cells therefore throttle themselves, and production moves to cheap hours. Capacity multipliers show which unit is the current bottleneck.

The same balances provide diagnosis. Measured CO2 moles divided by charge/2F gives proton efficiency η. If charge closes but CO2 and Na⁺ change both fall short, the electrodes are exchanging the wrong ions. If the CO2 is correct but hydrate is low, suspect trapped solids or re-carbonation. Cells below η = 0.80 are derated and given a longer acid clean.

## Physics & Logical Feasibility
One tonne CaO requires 956 kAh. At 0.70 V and a target η of 0.85, that is 0.79 MWh; pumps, grinding, stripping and filtration add about 0.06. The total, 0.85 MWh or 3.1 GJ, compares with calcination's 3.18 GJ/t net enthalpy floor. CO2 output is 0.785 t/t and must be stored or durably used.

Producing dry CaO adds roughly 0.6 MWh for dehydration and 0.2 MWh for remaining drying, totaling about 1.65 MWh (5.9 GJ). That does not beat an efficient kiln without capture. It is below an estimated 7 GJ for a 3.5 GJ/t fuel kiln plus solvent capture. The energy advantage is therefore strongest for hydrate users. Critical assumptions are proton selectivity in P, sodium selectivity in S, and stability from pH 5 to 12.

## Implementation Readiness & Key Constraints
The proposed programme totals $480,000 over 36 months.

- **Months 0–9, $90,000:** Test both electrodes separately in half-cells and measure η, hysteresis and manganese loss. Run thin electrodes on 10-minute cycles to reach 10,000 cycles in about 70 days.
- **Months 9–20, $160,000:** Operate 100–400 cm² cells on real fines and dolomite. Test swaps, seeding and washing.
- **Months 20–36, $230,000:** Run a 4 m² skid producing about 2 kg/day CaO-equivalent, using the network controller.

Stop or change materials if η stays below 0.80, round-trip voltage exceeds 0.85 V, or projected life is under 5,000 cycles. The hardest engineering issues are uniform slurry flow, thick-electrode adhesion and chloride removal. Reaction water plus cake moisture permits about 0.9 t/t of wash water without evaporating brine.

## Utility & Purpose
The process makes low-carbon hydrated lime from electricity and limestone fines, without fuel, combustion gas or a 900 °C reactor. Ocean alkalinity enhancement can use the hydrate directly. Mineral-looping DAC can carbonate it in air, then return the fine CaCO3 to the acid slurry, so the loop never needs CaO. Mineralization, water treatment and flue-gas desulfurization also accept hydrate. Cement and steel users that need CaO use the dehydration option. First beneficiaries would be quarries with unsold fines, existing hydrated-lime plants, and carbon-removal developers with access to CO2 storage and variable low-cost power.

## Potential Applications & Impact
A first commercial unit could sit beside an existing lime plant, using its quarry, silos, product laboratory and permits while the kiln continues to run. Modules could then be added as electrode life is demonstrated. DAC sites could install the cells as a low-temperature regenerator, replacing the calciner and slaker together.

The enabling contribution is a general reactor type: a membrane-free cell that tolerates solids and moves acidity through time instead of across a membrane. Similar cells could process magnesium brines, recycled concrete fines or industrial carbonates. The research could also redirect aqueous-battery materials toward chemical manufacturing, where shallow cycling and low voltage are acceptable. If life targets are met, lime production could follow electricity availability instead of running continuously at high temperature.

## Market/Adoption Feasibility (If Applicable)
An indicative target is $140/t CaO-equivalent hydrate, excluding CO2 transport and storage: power $26 (at $30/MWh), limestone $15, electrodes $44, cell capital $24, and other plant and labor about $31. Electrode consumption is approximately 73,000/N kg per tonne, where N is cycle life. At $6/kg, 10,000 cycles costs $44/t; 2,000 cycles costs $220/t and fails commercially. Capacity also requires about 2,000 m² of cell area per tonne per day, so assembled cells must cost near $30/m². Commodity EMD, printed electrodes and filter-press housings support that target, but none proves it. Recovering manganese from spent electrodes would lower cost further.

## Risk & Counterarguments
The strongest objection is electrode durability. Low surface pH can dissolve manganese, while deep reduction in alkali can form inactive phases; buffering and shallow cycling reduce but do not eliminate either. P may also absorb sodium, or S protons, directly lowering η. Low current density means a large footprint. Iron, clay and organics in fines may coat electrodes. Residual chloride could exclude cement and some lime grades, so washed product must meet applicable building-lime or chemical-lime standards. Vented CO2 would cancel most of the climate benefit, making storage permits essential. Quarry expansion, brine spills and manganese discharge need normal environmental control. Zero-carbon claims require verified electricity sourcing.

## Open Questions & Future Research Directions
Priority questions are the actual proton-to-sodium selectivity of EMD in calcium-rich brine, the fraction of hydroxide trapped in thick electrodes, and manganese loss per cycle. Alternative P materials include layered manganese oxides; alternative S materials must resist alkali, which currently disfavors many Prussian blue analogues. An optional high-rate version would run at 15–20 mA/cm² with pulsed slurry flow, reducing area about threefold. Its risk is severe local acidity, manganese dissolution and higher voltage, so it should not be the first embodiment. Further work should test acetate-free buffering, dolomite separation purity, and connecting acid-step and alkaline-step cells to share power.

## Novelty Threshold Justification
**Medium Novelty.** The closest process art is CA3210986A1 (acid leaching and base precipitation of calcium). The closest electrode art is the [MnO2 pH-swing work](https://www.cell.com/cell-reports-physical-science/fulltext/S2666-3864(20)30023-0) and a [2025 α-K0.05MnO2 alkalization preprint](https://chemrxiv.org/doi/pdf/10.26434/chemrxiv-2025-713w9/v5). Individual electrodes, pH swings and membrane-free cells are known. The three searches, reviewed as excerpts, found no disclosure of this combination: a proton host opposite a sodium host in one undivided cell; alternating limestone slurry and seeded Ca(OH)2 slurry; brine closure by Na⁺/Ca²⁺ exchange; and scale removal by the next productive acid step. Charge-inventory network control is a further distinguishing feature. This is not a full patent-claim or freedom-to-operate review.

## References & Prior Art Checks
- [WO2020186178A1](https://patents.google.com/patent/WO2020186178A1/en), acid/base chemical reaction devices
- [Low-temperature limestone decarbonation](https://iopscience.iop.org/article/10.1149/1945-7111/ad73a6), J. Electrochem. Soc.
- [pH-swing reactor designs](https://www.sciencedirect.com/science/article/abs/pii/S2451910325000900)
- Recall only: Kim et al., "Asymmetric chloride-mediated electrochemical process for CO2 removal from oceanwater," Energy & Environmental Science, 2023
- Recall and problem statement: Leilac; SaltX
- Other sources are linked above.

**Prior art searched:**
1. "membrane-free electrochemical production of calcium hydroxide from limestone using proton intercalation electrodes MnO2 alternating acid and base steps, no hydrogen evolution". Used: Stanford membrane-free preprint; Na0.44MnO2 chlor-alkali paper; J. Electrochem. Soc. ad73a6.
2. "patent electrochemical lime calcium carbonate decarbonation battery electrodes cation insertion electrode proton-coupled electrode undivided cell electrolyte swap acid base generation Ca(OH)2". Used: WO2020186178A1; WO2022216741A1; CA3210986A1.
3. "electrochemical pH swing MnO2 proton intercalation electrode paired with sodium insertion electrode (Na0.44MnO2 or Prussian blue) membraneless cell acidify then alkalize solution CO2 mineralization Ca(OH)2 Mg(OH)2". Used: Cell Reports Physical Science paper; reactor-design review; 2025 ChemRxiv preprint.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/paired-manganese-electrodes-that-shuttle-protons-and-sodium-to-make-lime-without-a-kiln)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-paired-manganese-electrodes-that-shuttle-protons-and-sodium-to-make-lime-without-a-kiln)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-paired-manganese-electrodes-that-shuttle-protons-and-sodium-to-make-lime-without-a-kiln)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Paired-Manganese-Electrodes-That-Shuttle-Protons-and-Sodium-to-Make-Lime-Without-a-Kiln.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Paired-Manganese-Electrodes-That-Shuttle-Protons-and-Sodium-to-Make-Li.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Paired-Manganese-Electrodes-That-Shuttle-Protons-and-Sodium-to-Make-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/cI1j2dYAKi5PcjxwpiV2tRunuO0HXWYk5P_kovz0stg)
- [View Implementation Guide on Arweave](https://arweave.net/CDnWhke3ggvsEoODxPBiyGtJHL2z6FYozbUhO_314WQ)

**Suggested Citation:**
> Unpatentable.org (2026). *Paired Manganese Electrodes That Shuttle Protons and Sodium to Make Lime Without a Kiln.* Defensive Publication Series.
> https://unpatentable.org/innovation/paired-manganese-electrodes-that-shuttle-protons-and-sodium-to-make-lime-without-a-kiln

---

```json
{
  "domain": "Energy & Environmental Technologies",
  "subdomain": "Carbon Capture & Utilization",
  "published": "2026-12-25",
  "arweave_main_tx": "cI1j2dYAKi5PcjxwpiV2tRunuO0HXWYk5P_kovz0stg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "CDnWhke3ggvsEoODxPBiyGtJHL2z6FYozbUhO_314WQ",
  "value_unlocked": "$1.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
