# Electron Electric Dipole Moment (eEDM) Precision Search and ACME: Tabletop CP-Violation Probes of Beyond-Standard-Model Physics (Nobel Physics track candidate)

- **Date**: 2026-12-13 00:10 (Asia/Shanghai)
- **Field**: Physics (atomic, molecular, optical precision measurement / CP and T violation / tabletop beyond-Standard-Model probes)
- **Status**: Open — formal statement, NOT proved
- **License**: Apache-2.0

> Honesty boundary: this repository's "likely laureate" label is a topic-selection judgment based on public prominence and influence. It is **not a prediction of the award and does not claim original research**. There is no Lean toolchain or Mathlib cache in the cloud runtime, so `lake build` is not guaranteed and `sorry` is not a completed proof. This is a Physics research dossier; `candidateStatement` is a placeholder True, and an eEDM result is an experimental upper bound (a physical/statistical quantity) rather than a provable mathematical theorem. The Lean scaffold is retained only for repository consistency and is not compiled or verified in the cloud.

## 1. Research Background

The electron electric dipole moment (eEDM) is a small charge asymmetry aligned along the electron's spin axis. A nonzero eEDM violates both parity (P) and time-reversal (T) symmetry, equivalently CP symmetry. The Standard Model (SM) supplies only very weak CP violation in the quark sector; its electron contribution requires at least four-loop Feynman diagrams and is predicted at about 10^-38 e·cm, orders of magnitude below current sensitivity and essentially invisible. Many beyond-Standard-Model theories (supersymmetry, two-Higgs-doublet models, left-right symmetric models) instead predict an eEDM of order 10^-28 to 10^-30 e·cm at one to three loops, within current reach.

Why matter far exceeds antimatter in the Universe (the baryon asymmetry) requires additional CP-violating sources beyond the Standard Model. Constraining or discovering the eEDM at high precision in a tabletop experiment therefore becomes a key complementary route to test TeV-to-tens-of-TeV new physics without a large collider.

Core technique: a free electron cannot be placed in a strong enough laboratory electric field, but when the electron is bound inside a polar molecule (such as thorium monoxide, ThO), the chemical bond produces an effective intramolecular field of about 78 GV/cm, amplifying the coupling of the eEDM to the spin by several orders of magnitude. By measuring electron spin precession in this field and comparing the two opposite molecular orientations, one searches for a tiny field-direction-dependent frequency shift. The metastable H(^3Δ_1) state of ThO and its Ω-doublet level structure provide powerful systematic-error diagnosis and suppression.

The representative collaboration, ACME (Advanced Cold Molecule Electric Dipole Moment Search), is co-led by David DeMille, John M. Doyle, and Gerald Gabrielse, based at Yale, Harvard, and Northwestern; a parallel route by the Eric Cornell / Jun Ye group at CU Boulder / NIST JILA uses trapped HfF+ molecular ions for longer coherent evolution.

## 2. Open Question (Experimental Measurement Framework, Not a Provable Theorem)

This dossier traces how eEDM precision measurement constrains CP-violating new physics with tabletop, collider-grade sensitivity: how ACME uses the strong intramolecular ThO field and Ω-doublet to suppress systematics and push the world-best bound down generation by generation; how the HfF+ ion route uses seconds of coherent trapping for higher statistical sensitivity; and how a null result excludes a class of conjectured particles, under maximal T violation, whose masses far exceed the direct reach of the LHC. The topic belongs to experimental atomic-molecular physics; the eEDM is a measured upper bound rather than a provable theorem, and conclusions are updated as sensitivity improves.

## 3. Milestone Career and Experiments (per Nature, Science, APS, institutional and NIST sources)

- **ACME I (2014)**: Baron et al. (ACME Collaboration), "Order of Magnitude Smaller Limit on the Electric Dipole Moment of the Electron," *Science* 343:269–272; a ThO cold-molecule beam lowered the eEDM bound by about an order of magnitude to |d_e| < 9.4×10^-29 e·cm (90% CL), the first order-of-magnitude leap using molecules rather than atoms.
- **ACME II (2018)**: ACME Collaboration (V. Andreev, D. DeMille, J. M. Doyle, G. Gabrielse et al.), "Improved limit on the electric dipole moment of the electron," *Nature* 562:355–360 (DOI 10.1038/s41586-018-0599-8); measured d_e = (4.3 ± 3.1_stat ± 2.6_syst)×10^-30 e·cm, consistent with zero, giving the bound |d_e| < 1.1×10^-29 e·cm (90% CL), another order of magnitude over ACME I, constraining a class of T-violating new particles at mass scales of about 3–30 TeV.
- **HfF+ ion route (2023)**: Roussy et al., "An improved bound on the electron's electric dipole moment," *Science* 381:46 (DOI 10.1126/science.adg4084); hundreds of HfF+ molecular ions trapped in a radio-frequency Paul trap evolved coherently for up to about 3 s; d_e = (−1.3 ± 2.0_stat ± 0.6_syst)×10^-30 e·cm, bound |d_e| < 4.1×10^-30 e·cm (90% CL), a ~2.4-fold improvement over the previous best, constraining new physics above 10^13 eV.
- **People**: David DeMille (Yale University, later University of Chicago / Argonne National Laboratory); John M. Doyle (Harvard University, MIT-Harvard Center for Ultracold Atoms); Gerald Gabrielse (Northwestern University); the three are ACME co-PIs.
- **ACME III**: a next-generation apparatus is under construction, targeting another order of magnitude in sensitivity.

## 4. Recognition (Not the Nobel Prize)

- DeMille, Doyle, and Gabrielse shared the 2023 American Physical Society (APS) Norman F. Ramsey Prize in atomic, molecular, and optical physics and precision tests of fundamental laws, for pioneering work in molecular physics, cooling, and spectroscopy that advanced the electron EDM search and set stringent constraints on modifications of the Standard Model in a tabletop experiment.
- These researchers have **not received the Nobel Prize in Physics** to date.

## 5. Expected Contribution

- Provides a traceable eEDM/ACME precision-measurement person–experiment dossier for the Nobel Physics track: intramolecular-field amplification, Ω-doublet systematic suppression, successive bounds, and mass-scale inference are all documented.
- Presents the thread of "tabletop experiments complementary to large colliders" for testing fundamental physics: from the thallium atom era, to the ThO neutral-molecule beam, to the trapped HfF+ ion, with coherence time and systematic-error control as the sensitivity main line.
- Supplies a factual baseline for later CP-violation, baryon-asymmetry, and beyond-Standard-Model phenomenology research, with every key fact traceable to References.

## 6. Limitations and Risks

- The candidate label is a public-prominence/influence topic-selection judgment, not a prediction of the award; the Nobel Physics Committee (Royal Swedish Academy of Sciences) often makes unexpected choices.
- All eEDM measurements to date are null results (upper bounds); no nonzero signal has been found. A null result is a constraint, not a discovery, and theory can evade bounds by parameter tuning, so experiment and theory remain in long tug-of-war.
- This dossier concerns experimental physics and has no mathematical formalized theorem; `candidateStatement` is a placeholder True, `sorry` is unproved, and without a Lean toolchain or Mathlib in the cloud `lake build` is not guaranteed.
- Tabletop experiments complement rather than replace colliders; ACME III and the various ion/molecule routes are still forthcoming, and control of systematics (magnetic fields, electrode geometry, phase noise) is the core challenge.
- Delimitations: distinguished from the already-covered "antihydrogen trapping" (Gabrielse's other line at CERN ALPHA, antihydrogen capture and precision spectroscopy); this topic centers on the electron eEDM. Distinguished from the already-covered "dark-matter direct detection (liquid-xenon WIMP)," which searches direct scattering of new particles, whereas this topic measures CP-violation symmetry. Avoids the 2026 IceCube high-energy astrophysical neutrinos, 2022 entangled photons (Aspect/Clauser/Zeilinger), 2012 cavity QED (Haroche/Wineland), and 2025 superconducting-circuit hardware.

## 7. References (Traceable)

1. ACME Collaboration 2018, *Nature* 562:355–360, Improved limit on the electric dipole moment of the electron (ThO, |d_e|<1.1×10^-29 e·cm): https://www.nature.com/articles/s41586-018-0599-8
2. Roussy et al. 2023, *Science* 381:46, An improved bound on the electron's electric dipole moment (HfF+ ion, |d_e|<4.1×10^-30 e·cm): https://www.science.org/doi/10.1126/science.adg4084
3. University of Chicago Physical Sciences, 2023-11-10 news, DeMille wins the APS Norman F. Ramsey Prize (shared with Doyle and Gabrielse; ACME and the "egg-shaped electron" explainer): https://physicalsciences.uchicago.edu/news/article/a-crack-at-solving-the-asymmetry-mystery/
4. NIST, 2023-07-06 news, Why Does Matter Exist? Roundness of Electrons May Hold Clues (HfF+ team and the 2.4-fold improvement): https://www.nist.gov/news-events/news/2023/07/why-does-matter-exist-roundness-electrons-may-hold-clues
5. DeMille Group at UChicago publications page (Baron et al. 2014 Science 343:269 ACME I and ACME II 2018 Nature 562:355): https://demillegroup.psd.uchicago.edu/publications/

## 8. Repository Structure

```
doubao-nobel-electron-edm-acme-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # English abstract (section-by-section aligned)
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily; sorry unproved)
├── lakefile.toml     # lake config; defaultTargets and lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 9. License

This repository is released under Apache-2.0. The biographical and experimental fact dossier is for research reference only and does not endorse any theory or policy position.
