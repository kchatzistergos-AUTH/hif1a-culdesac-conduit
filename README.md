# HIF-1α — Cul-de-sac / Conduit Model

Interactive supplementary visualization for Daiou A *et al.* (in revision, *Nature Cell Biology*, NCB-A51240).

A single switch decides where glucose carbon goes in the cardiomyocyte. When HIF-1α is active, carbon is shunted into dead-end products — lactate, glycogen, and TCA overflow — and proliferation stalls (the **cul-de-sac**). Switch HIF-1α off and the same carbon is rerouted through citrate and ACLY into de novo fatty acids (the **cardioblastic conduit**), driving cardiomyocyte proliferation.

[**▶ Open the interactive →**](https://kchatzistergos-auth.github.io/hif1a-culdesac-conduit/)

![Cul-de-sac / Conduit — two-state preview](thumbnail.png)

## How to use it

- **Flip the HIF-1α master switch** at the top of the right panel — the carbon "trains" reroute live across the transit map. Dead-end stations close, the PDH gate opens, glutamine feeds the cycle, and the proliferation terminus lights up.
- **Click any station** (Glucose, Pyruvate, Lactate, Citrate, Palmitate · Stearate, …) to inspect the enzyme step and the measured GC-MS log₂ fold change.
- **Pharmacology bench** (active only in the HIF-1α ON / WT state): toggle 2-DG, DCA, SKF, MZ-101, or BMS to place each inhibitor's T-bar on the relevant enzyme and read the confirmed NKX2-5 outcome. The DCA → 2-DG + DCA → + BMS sequence reproduces the chemical rescue and its reversal.

The interactive runs entirely in the browser — no installation, no data sent anywhere. Tested on current Chrome, Firefox, Safari, and Edge.

## Underlying model

Convergent genetic and pharmacological evidence in human iPSC-derived cardiomyocytes, 3D cardiac organoids, and four in vivo mouse systems (E9.5–E18.5 embryos, P1 and P7 cryoinjury, and adult cardiomyocyte-specific HIF-1α knockout post-MI). The pharmacology bench reflects single-agent and combination NKX2-5 outcomes measured in WT cells; PDK1/PDH is the master gatekeeper. Schematic for visualization — not to scale.

## Cite as

Daiou A *et al.* (in revision, *Nature Cell Biology*, NCB-A51240). Interactive cul-de-sac / conduit model. Available at: https://kchatzistergos-auth.github.io/hif1a-culdesac-conduit/

> The citation will be updated with the DOI on acceptance.

## License

Released under the **Creative Commons Attribution 4.0 International** license (CC BY 4.0). You are free to share and adapt this work with attribution to the cited manuscript. See [`LICENSE`](LICENSE).

## Contact

K. Chatzistergos · [kchatzistergos@bio.auth.gr](mailto:kchatzistergos@bio.auth.gr)
Aristotle University of Thessaloniki
