# Dose-Coded Quantum Sensor for One-Sided TNT Confirmation at Metal-Detector Alarms

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Quantum Machine Learning](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=quantum-machine-learning)

---

### Why We Invented This Technology
Landmines and explosive remnants killed or injured at least 6,929 people in 2025, the highest toll in five years; 84% of those whose status was known were civilians, and at least 1,690 were children (Landmine Monitor 2026, November 2026, https://the-monitor.org/online-reader/landmine-monitor-2026). Today's main tools, metal detectors followed by careful digging, cannot tell mine metal from scrap; the best direct alternative, a handheld magnetic resonance detector, is listed as handling RDX only, with TNT still pending (GICHD Innovation Award 2026 document, https://www.gichd.org/fileadmin/uploads/gichd/Photos/Innovation_Award_2026/Magnetic_Resonance_%E2%80%93_From_Detecting_Anomalies_to_Accurate_Detection_of_Landmines__MRead_.pdf), although a 2006 paper put TNT in roughly 60% of mines and found its scans too slow for field work (https://arxiv.org/pdf/cond-mat/0612010). The new opening is 'Direct-decision quantum sensing for classifying transient NMR signals' (arXiv preprint, November 2026, https://arxiv.org/abs/2611.09512), which trains a sensor qubit's controls to answer a classification question directly, alongside a superconducting-qubit experiment that beat optimized conventional protocols at sorting magnetic fields into two classes (arXiv preprint, August 2026, https://arxiv.org/abs/2608.17400). Neither tested explosives: the NMR work is analytical and numerical, and applying it to TNT's related quadrupole resonance signal is our inference, so this is a newly plausible route rather than a proven one. If nothing changes, families keep risking injury or leaving land unused while clearance teams spend time on harmless metal.

### The Innovation
## Abstract
A field sensor confirms TNT at a metal-detector alarm by testing how the target responds to radio-frequency "dose" instead of waiting for a clean spectrum. Borrowing the dose-response assay and untreated check plot from crop protection, it fires an eight-train code whose ±1 weights cancel radio noise and any clutter that scales linearly with pulse strength. TNT survives because its nitrogen-14 response bends and reverses at high dose. A trained atomic magnetometer turns each echo train into one evidence number. Four nitrogen line groups are rotated so that slow TNT recovery overlaps useful measurement. The decision rule has only two outputs, "TNT CONFIRMED" and "NOT SURE – TREAT AS MINE". No safe verdict exists.

## Background & Prior Work
Nuclear quadrupole resonance (NQR) is TNT-specific but slow: [one review](https://www.researchgate.net/publication/226443092_Nuclear_Quadrupole_Resonance_for_Explosive_Detection) reports 200 s for 300 g of TNT against 2 s for RDX. [US 6,392,408](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6392408) inverts echo signs mid-train to cancel ringing, and [US 7,791,342](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7791342) uses composite refocusing pulses. Neither, in the excerpts found, uses nonlinear dose response as the discriminator.

The incumbent is careful hand excavation of every alarm. For confirmed TNT, this design should give an answer about 6× faster, without digging over the mine.

*Basis: excavation ≈15 min per alarm (recalled planning figure, highly variable); this design ≈1 min placement + 1.5 min measurement = 2.5 min (estimate); 15 ÷ 2.5 = 6.*

## Competitive Landscape & Strategic Edge
Dual-sensor detectors combining metal detection and ground-penetrating radar judge shape, not chemistry. Dogs and rats sense explosive vapour but usually indicate an area, not one specific alarm. Earlier NQR systems were chemically specific but hampered by TNT's slow recovery and by broadcast interference. [Atomic magnetometer arrays](https://link.aps.org/accepted/10.1103/PhysRevApplied.6.064014) have shown unshielded NQR near 1 MHz, with 20-fold suppression of a radio station and about 1.7 fT/√Hz sensitivity. The shared blind spot is treating pulse strength as a setting to optimise once. Here, pulse strength is the question being asked, and clutter and TNT give mathematically different answers.

## Core Concept
**1. The dose code.** In powdered or cast TNT, a preparation pulse of nominal flip angle x yields a signal approximately proportional to j₁(x) = (sin x − x cos x)/x². This peaks near x = 2.08 rad (119°), crosses zero near 257°, then reverses. Coil ringing, magnetoacoustic response and other linear clutter scale directly with pulse amplitude. Radio interference does not depend on it. One code word therefore contains eight spin-locked echo trains:

| Preparation pulse | Trains | Weight |
|---|---|---|
| +A | 3 | +1 |
| −A (phase reversed) | 3 | −1 |
| +3A | 1 | −1 |
| −3A | 1 | +1 |

The weights sum to zero, removing constant terms, including ringing from the identical refocusing pulses. The dose-weighted sum is also zero (3A + 3A − 3A − 3A), removing every linear term. This holds at any depth, because depth rescales all doses together. The TNT output is:

S(x) = 6 j₁(x) − 2 j₁(3x)

At x = 2.08, S = 2.94, which is 84% of the signal-to-noise of eight conventional optimum trains. That is the price of clutter rejection. Dose must be changed by *amplitude*, with pulse length and shape fixed, because only then does linear clutter scale exactly.

**2. Pulse parameters (design estimates).**
- Excitation coil: 30 cm diameter, actively damped after each pulse.
- Preparation pulse: 400 µs; A ≈ 0.27 mT and 3A ≈ 0.81 mT peak at 10 cm.
- Peak power: about 0.5 kW at A and 5 kW at 3A, for a loaded Q near 40.
- Refocusing pulses: fixed at level A, 2 ms spacing, 200 echoes, in a 0.45 s slot.
- A pickup loop measures actual coil current and trims the amplitude ratio to 3.00 ± 0.5%. A 0.5% error leaks about 0.5% of the ringing in the A trains.
- With A set for 10 cm, S stays above about 55% of its peak from 5 to 15 cm.

**3. Line rotation.** Growers rotate pesticide modes of action so that no single target is overused. TNT has six inequivalent nitrogen sites, each with one upper (ν₊) line, recalled as lying roughly between 837 and 871 kHz. Four separated ν₊ groups therefore belong to different sites and recover largely independently. The sequencer fires groups 1–4 and then a check slot, returning to each group every 2.25 s. Assuming a relaxation time T₁ ≈ 4 s, each group recovers to 43%. The combined information rate is about 3.2× that of one group pulsed at its own optimum interval. A soil probe sets frequencies, since the lines drift by roughly 0.1–0.2 kHz/K (recalled). Groups occupied by a broadcaster are dropped after a pre-listen.

**4. The untreated check plot.** The fifth slot runs the identical dose code at a frequency at least 6 kHz from any known TNT line. A response there means the soil or metal is behaving nonlinearly, as rusty ferrous scrap may. It can only veto a YES.

**5. The trained quantum sensor.** An array of optically pumped ⁸⁷Rb vapour cells, tuned to about 7 Hz/nT (≈120 µT bias at 843 kHz), is wired as gradiometers. During transmit pulses the atoms are detuned, and spin-damping feedback restores them afterwards. In each train, trainable controls set the bias detuning, spin-rotation phase φₖ and stroboscopic probe strength gₖ for 12 echo segments. The detected light feeds one integrator, producing **one scalar per train**, not a spectrum. The code's ±1 weight is applied as a 0°/180° atomic phase, so electronic offsets cancel too.

Training is hardware-in-the-loop. A small coil injects synthetic TNT echoes covering the expected temperature, depth and decay ranges, and parameter-shift or finite-difference gradients update the controls. The objective is the mean growth of log-evidence per second, not classification accuracy. The dose weights are locked and never trained, so learning cannot undo clutter cancellation. Final validation uses real TNT.

**6. One-sided evidence.** Before each word, a hardware random bit s reverses all preparation phases and the matching readout sign. External interference, which cannot know s, becomes symmetric about zero *whatever its original distribution*. Pulse-linked linear clutter, which does follow s, is already nulled by the dose code. For each word output y, scaled using earlier data only:

E = average over λ ∈ {0.5, 1, 2} of [1 + tanh(λy)]

Because tanh is odd, E averages exactly 1 when y is symmetric, so the running product is a valid betting-style test. The algorithm is:

1. Pre-listen, measure soil temperature and trim the coil.
2. Run an 18 s block: one eight-train word for each of four groups, plus one check word.
3. Multiply the group evidence values into the running total.
4. If the check evidence reaches 20, stop: **NOT SURE**.
5. If total evidence reaches 1,000 at a block end, report **TNT CONFIRMED**.
6. After seven blocks (126 s), or on any fault, report **NOT SURE – TREAT AS MINE**.

By Ville's inequality, the false-confirmation probability is at most 1 in 1,000 per alarm, provided the symmetry and null conditions hold. There is no lower threshold, "clear" message or low-score display. Weak evidence is logged for engineers but never shown to the operator.

**7. Expected speed.** For 240 g of TNT (PMN class) centred 10 cm from the sensor, thermal polarisation near 4.5 × 10⁻⁸ gives about 1.7 fT per fully recovered site, including a disc-shape correction. At 43% recovery, 0.3 fT/√Hz effective noise and 50 ms effective integration, each train has a signal-to-noise near 0.47 and each word near 1.3. That yields about 0.46 nats per word. Reaching ln(1,000) plus an allowance for unknown parameters takes about 18 words, or **five blocks (≈90 s)**.

**Optional embodiment.** Proton pre-polarisation with level crossing, [demonstrated on landmine TNT](https://www.researchgate.net/publication/230188613_H-14N_Double_Resonance_of_TNT_from_a_Land_Mine), could boost the signal. It needs stronger switched fields, which might actuate magnetic fuzes, so it is excluded from the primary design.

## Physics & Logical Feasibility
The linear null is algebraic, and the nonlinear TNT response follows from spin-1 powder averaging. The refocusing train will modify the simple j₁ curve, so the exact S(x) must be measured on reference TNT; clutter cancellation does not depend on that curve. Calculated soil thermal noise is near 0.01 fT/√Hz, well below sensor noise.

The critical assumption is 0.3 fT/√Hz *effective field noise* after interference rejection. The published unshielded array reached about 1.7 fT/√Hz. Since time scales with noise squared, that level would need roughly 32× longer, so this is a go/no-go requirement. T₁ ≈ 4 s and echo-train decay ≈ 200 ms are also assumptions. Charges of 100 g at 12 cm carry about one-tenth the information and would normally return NOT SURE. Metal-cased charges are shielded and always should.

## Implementation Readiness & Key Constraints
The components exist separately; the integrated instrument is early-stage. A human-team roadmap, with estimated costs, is:

- **Years 1–2 ($6M):** measure TNT dose curves, T₁ and site independence; test the null on ringing and rusty scrap.
- **Years 3–5 ($12M):** build the multi-cell array and demonstrate 0.3 fT/√Hz unshielded.
- **Years 6–8 ($12M):** train, ruggedise, and run blind trials on inert lanes and controlled TNT.
- **Years 9–10 ($8M):** independent evaluation and pilot manufacture.

The estimated total is $38M. Dependencies include licensed explosive facilities, linear kilowatt amplifiers and uniform vapour cells. The work should stop if the year-5 noise target is missed by more than 2×, since confirmation would then take over six minutes.

## Utility & Purpose
Excavation puts a person's hands and face close to a possible live mine. A confirmed YES lets a team stop digging, mark the spot and choose remote or in-place destruction under its own procedures. It also provides direct chemical evidence that an area is mined, helping survey teams locate mine rows and direct resources. Immediate use cases are technical survey and high-suspicion alarms where PMN, PMD-6 or larger non-metallic TNT mines are expected. Beneficiaries are deminers, national mine-action authorities and farming communities awaiting land. The device does not clear land, and a NOT SURE leaves every existing excavation duty unchanged.

## Potential Applications & Impact
The dose code is an enabling method for any weak resonance hidden beneath linear clutter. Peaceful extensions include:

- verifying nitrogen-containing medicines through packaging;
- screening parcels for explosives;
- checking bulk agrochemicals for counterfeit ingredients;
- rejecting ringing in low-field magnetic resonance.

For quantum machine learning, the concept suggests a useful division of labour: physics-enforced constraints guarantee what must be rejected, while training improves only how quickly evidence accumulates. It also replaces "classification accuracy" with "evidence per second under a guaranteed error limit", a better objective for safety-critical sensors. Longer term, one-sided outputs could become a design norm wherever a missed hazard is far worse than an unresolved reading.

## Market/Adoption Feasibility (If Applicable)
An initial unit cost of $40,000–$60,000 is a planning estimate, dominated by lasers, vapour cells and the amplifier. One unit would be shared by several lanes instead of issued to every deminer. Open publication allows regional assembly and servicing, although vapour cells would probably remain specialist parts. Consumption of roughly 200 W suits a portable battery pack on a small cart or boom. Adoption depends on independent blind trials and acceptance within national standards and operating procedures. Falling costs in chip-scale lasers and atomic sensors should help. Donor procurement is the likeliest first market, since affected communities rarely buy equipment directly.

## Risk & Counterarguments
The strongest objection is that most alarms are scrap, and this device cannot dismiss them. Used everywhere, it would add about three minutes per scrap alarm, so it should be used selectively. The transmitted field might affect electronic or magnetic fuzes; remote placement, standoff and fuze-specific exclusion lists are mandatory. Ferrous nonlinearity could defeat the null, and the check frequency may not catch every case. Broadcast interference may overwhelm the array. Operators may misread NOT SURE as reassurance, so wording, colour and training need human-factors testing. Transmission near broadcast bands and possession of TNT standards require permits.

## Open Questions & Future Research Directions
Key questions are how far the spin-locked dose curve departs from j₁, and whether the 3A pulse disturbs neighbouring line groups. T₁, decay time and crystal form should be measured in aged TNT recovered from mines. Larger codes that also cancel cubic clutter deserve study, as do pulse shapes with sharper frequency selectivity. Entangled paired cells may reduce quantum noise, but only after external interference falls below the sensor floor. Mine-specific dose ladders could extend reach to smaller charges. Field researchers should test whether early TNT confirmation actually reduces total survey time and excavation accidents.

## Novelty Threshold Justification
**Medium Novelty.** Trained direct-decision sensing is not claimed broadly: [quantum computational sensing](https://arxiv.org/html/2507.16918) exists, and a paper titled ["Direct-decision quantum sensing for classifying transient NMR signals"](https://arxiv.org/pdf/2611.09512) surfaced, though its full content was not reviewed. Atomic-magnetometer NQR is covered by [US 7,521,928](https://patents.google.com/patent/US7521928B2/en), and echo-sign ringing cancellation by US 6,392,408. What appears new is the 3:3:1:1 amplitude code that nulls constant and linear clutter at every depth while retaining TNT's nonlinear response. This is combined with site rotation, atomic-phase weighting, and random-polarity, one-sided evidence. The limited search found no such mechanism, but it was not a legal clearance search.

## References & Prior Art Checks
Search results were reviewed as excerpts, not full documents. Besides the sources linked above:

- [Bayes-optimal detection of TNT by NQR](https://arxiv.org/pdf/cond-mat/0612010) – expects TNT NQR mainly to confirm other sensors' finds.
- [Fundamentals of Pulsed Nitrogen-14 Quadrupole Resonance](https://www.researchgate.net/publication/227063553_Fundamentals_of_Pulsed_Nitrogen-14_Quadrupole_Resonance) – powder flip angles.
- [US 9,575,147](https://patents.google.com/patent/US9575147B2/en) – NQR interference removal.

**Prior art searched:**
1. "TNT nitrogen-14 NQR landmine detection flip angle powder nutation amplitude-varied preparation pulse cancel acoustic ringing interference spin-locking multiple line frequencies T1 relaxation". Used: US 6,392,408; US 7,791,342; cond-mat/0612010; the NQR explosive-detection review; the pulsed NQR fundamentals paper; the double-resonance TNT paper.
2. "quantum computational sensing trained variational quantum sensor binary classification of RF magnetic signals direct yes/no decision atomic magnetometer". Used: arXiv 2507.16918; arXiv 2611.09512.
3. "radio-frequency atomic magnetometer array unshielded detection nuclear quadrupole resonance TNT explosives interference mitigation sequential detection patent". Used: Cooper et al., *Physical Review Applied* 6, 064014; US 7,521,928; US 9,575,147.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/dose-coded-quantum-sensor-for-one-sided-tnt-confirmation-at-metal-detector-alarms)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-dose-coded-quantum-sensor-for-one-sided-tnt-confirmation-at-metal-detector-alarms)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-dose-coded-quantum-sensor-for-one-sided-tnt-confirmation-at-metal-detector-alarms)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Dose-Coded-Quantum-Sensor-for-One-Sided-TNT-Confirmation-at-Metal-Detector-Alarms.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Implementation-Guide-Dose-Coded-Quantum-Sensor-for-One-Sided-TNT-Confirmation-at-Metal-Dete.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Industry-Impact-Report-Dose-Coded-Quantum-Sensor-for-One-Sided-TNT-Confirmation-at-Metal-De.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/oBE1MAn3MP_wGqopLKeInZryADST-0uVij7kNAqqo9g)
- [View Implementation Guide on Arweave](https://arweave.net/2FwutBIIYw8RaJ_wnhYrCkAVo8QctnIZgm5f3aupF5c)

**Suggested Citation:**
> Unpatentable.org (2027). *Dose-Coded Quantum Sensor for One-Sided TNT Confirmation at Metal-Detector Alarms.* Defensive Publication Series.
> https://unpatentable.org/innovation/dose-coded-quantum-sensor-for-one-sided-tnt-confirmation-at-metal-detector-alarms

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Quantum Machine Learning",
  "published": "2027-01-01",
  "arweave_main_tx": "oBE1MAn3MP_wGqopLKeInZryADST-0uVij7kNAqqo9g",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "2FwutBIIYw8RaJ_wnhYrCkAVo8QctnIZgm5f3aupF5c",
  "value_unlocked": "$3.65B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
