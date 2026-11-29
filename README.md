# Nanopore interactive demos

Two interactive demos for the lecture on nanopores and single-molecule technologies for nanomedicine,
Department of Chemistry, Imperial College London. Each demo runs entirely in the browser from a single
HTML file, needs no network connection once loaded, and works on a phone, a laptop, or a lecture-theatre
projector.

**Live site:** https://ivanov-ic.github.io/nanopore-demos/

| Demo | What it shows |
|---|---|
| [N1.1 The pore as a molecule counter](https://ivanov-ic.github.io/nanopore-demos/n1-1-pore-counter.html) | How a nanopore turns single molecules into a current signal: each dip is one molecule, its depth gives the size, and its rate gives the concentration. |
| [N1.2 How many events do you need?](https://ivanov-ic.github.io/nanopore-demos/n1-2-event-statistics.html) | Why a single-molecule measurement of a rare biomarker still needs a long recording: counting statistics for healthy and patient samples. |

## N1.1 The pore as a molecule counter

A cylindrical pore in a thin membrane separates two chambers of 0.1 mol dm⁻³ KCl. A voltage drives an ionic
current, and every molecule that threads through the pore blocks part of it.

- **Slow motion.** One translocation, stretched in time, with the particle (or a DNA strand) and the current
  trace drawn from the same clock, so that the dip begins when the particle enters the pore.
- **Live record.** A 1 s window of the current that scrolls in real time and follows every control.
- **Long record.** A 2, 10, or 60 s record in which each protein's events are drawn in its own colour.
- **Molecules.** A protein modelled as a sphere (one or two species), a 9.1 kbp DNA carrier, and the same
  carrier with targets bound at three sites. Keys 1, 2, and 3 switch the view.
- **Teaching points.** The depth of a dip reports the size and the rate reports the concentration. Proteins
  of similar size give dips that overlap, which is why a bare nanopore is not selective, and why a
  position-encoded DNA carrier, whose bound targets are read as peaks at known fractions of its length, is
  used to give selectivity.

### The DNA as a polymer

For the DNA modes the slow-motion view draws the molecule as a worm-like chain: a coil on the cis side that
shrinks and a tail on the trans side that grows, sliding along its own path through the pore, with an inset
that shows the pore and the chain to scale (70 nm across). The chain is a three-dimensional freely rotating
chain, with a bond angle chosen so that its tangents decorrelate as exp(−s/l<sub>p</sub>), projected onto the page. Its
stiffness is the persistence length shown beside it, and its coil size matches the radius of gyration in the
readouts.

| Quantity | Model |
|---|---|
| Contour length | 9100 bp × 0.34 nm = 3.09 µm |
| Persistence length | l<sub>p</sub> = 46 nm + l<sub>B</sub>/(4A²κ²), the Odijk–Skolnick–Fixman electrostatic term, with Bjerrum length 0.714 nm, charge spacing A = 0.17 nm, and inverse Debye length κ; 51.7 nm at 0.1 mol dm⁻³ and 46.6 nm at 1 mol dm⁻³ [11, 12, 13] |
| Coil size | Radius of gyration from the Benoit–Doty formula for a worm-like chain, 225 nm at 0.1 mol dm⁻³ [14]; excluded volume is not included |
| Effective charge | Manning condensation, ξ = l<sub>B</sub>/A = 4.2, so 1.4 e per nm remain [15] |
| Salt | KCl from 0.1 to 1 mol dm⁻³; conductivity from the molar conductivity of KCl, which changes the open-pore current, the noise, the capture rate, and the DNA level |
| DNA level | A rod of effective diameter 2.8 nm (assumed) in the pore, which blocks a fraction r = (d<sub>DNA</sub>/d)² of the channel but not the access resistance: ΔI = I₀ R<sub>ch</sub> r/(R<sub>ch</sub> + R<sub>acc</sub>(1 − r)). It gives about 47 pA at the paper-conditions preset, so it follows the voltage, the salt, and the pore; the peak sizes are scaled with it. |
| Chain speed | v = v₀ (1 + κ s) exp(e(s)), with e a correlated noise along the chain, κ = 0.7, a relative fluctuation of 0.7, and a correlation length of 0.05 of the contour. These three numbers are fitted so that the targets at the design positions 0.18 and 0.48 appear at 0.22 ± 0.08 and 0.54 ± 0.10 along the event, close to the measured 0.21 ± 0.07 and 0.55 ± 0.11. [5, 16, 17] |

The peak positions can be taken **as measured** (drawn from the paper's distributions) or **from the chain
model**, which puts each target at its design position on the contour and lets the chain speed decide when its
peak appears. The animation uses the same clock either way, so a bead reaches the pore at the moment its peak
is drawn on the trace. A table compares the model's positions with the paper's, and a small chart shows the
fraction of the contour that has passed the pore against time for the passage on screen.

What the model does not claim: the speed-up is fitted, not predicted. A simple balance between the drag of the
cis coil and the trans tail gives an almost constant speed, and thermal motion along the chain would scatter
the positions by well under 0.01, so the speed-up and the fluctuations stand for whatever else acts in the
pore (slow threading of the leading end, tension propagation, interactions). The fit is not unique, and the
paper's measurements were made in 2 mol dm⁻³ LiCl.

### Finding the peaks in the noisy trace

With targets bound, N1.1 runs the analysis the paper applies to each detected event on the simulated, filtered,
noisy trace: take the median level of the event, then look for features at least two samples long that lie more
than 4σ below it (nearby fragments are merged, because noise can split one wide feature), and record where
along the event each one falls. The positions go into a histogram that should show clusters near the design
positions and close to the paper's measured values, and the caption compares the fraction of events with a peak
with what the model put in.

A **width rule** rejects features wider than 100 µs or 40 µs, as the paper's selection rules do. The preset
**Folding mimics a site** turns on 63 per cent folded events with the rule off: the folds appear as a cluster of
false sites at a low fractional position, which is the confusion the paper had to remove by amplitude, width,
and manual checking. A fold shorter than the limit still gets through, and a limit that is too tight also
rejects some true peaks, which shows the trade-off. **Download events (CSV)** saves the detected events with
their time, class, dwell time, depth, the number of peaks the model put in, the number found, and their
positions, for analysis outside the demo.

### What is computed

| Quantity | Model |
|---|---|
| Open-pore conductance | G = σ / (4L/πd² + 1/d), a cylinder plus access resistance [1] |
| Blockade by a sphere | DeBlois and Bean [2], ΔR/R = a³F / (d²L<sub>eff</sub>), with F = 1/(1 − 0.8 (a/d)³) and an effective length L<sub>eff</sub> = L + 0.8 d. This is a first-order approximation, least reliable for thin membranes (L below d) and tight fits (a/d above about 0.6); the page warns when it is outside that range, and finite-element or access-region models do better [10]. |
| Capture rate | η c N<sub>A</sub> (4D·d/2 + μI₀/σ): the Smoluchowski diffusion limit plus the drift flux through a hemisphere around the pore, with D from the Stokes–Einstein relation and μ = zeD/k<sub>B</sub>T; background in [3, 4]. Electro-osmosis is ignored. |
| Noise | Johnson noise 4k<sub>B</sub>TG plus one constant excess term, through a single-pole filter with equivalent noise bandwidth πB/2 |
| Detection | A dip is counted when the filtered current passes a threshold of n times the rms noise, with a hold time and a refractory period; the expected histogram shape is built by running 1000 model events through the same filter and detector |

### The DNA carrier models

The 9.1 kbp three-site carrier follows the carrier described in Ren et al. [5], whose main text gives the
design positions (0.18, 0.48, and 1.0 of the contour), the measured fractional positions with their spreads
(0.21 ± 0.07, 0.55 ± 0.11, and 0.98 ± 0.02), the binding ratios (about 13 per cent per site in the variant
panel, and 18.4 per cent of events with all three sites bound for full-length RNA), and reference peak
sizes for protein-bound 10 kbp carriers. A bound site adds a peak above the DNA level at its position, with
position along the contour read as time at constant speed.

The following are **not** in the main text of [5], so the demo exposes them as editable parameters in a
table, each tagged as assumed or as a reference value, and they are placeholders until replaced from the
paper's Supplementary Figs. S18 to S22 or the raw traces [6]:

- the DNA level (47 pA, assumed from the 10 kbp folding ratio);
- the dwell time and the noise;
- the peak amplitude and width at the first site, and for RNA targets generally (the reference values used
  are the S and N protein values for 10 kbp carriers);
- the fraction of the event covered by a fold.

The DNA level is computed from a rod model (an assumed effective diameter), and the secondary peaks have the
paper's empirical sizes in pA, scaled with that level. The
paper's measurements used a quartz nanopipette in 2 mol dm⁻³ LiCl, which the demo does not model.

## N1.2 How many events do you need?

A nanopore sees one molecule at a time, so the fraction of carrier events that carry a bound target is a
count, and a count has an uncertainty of about 1/√N.

- **Capture rate** of a 48.5 kbp-class DNA carrier into the pore, from the same diffusion plus drift model
  as N1.1, with a 2 ms dwell.
- **Binding** of a target to one aptamer per carrier, using the exact two-component equilibrium [7]. The
  carriers are not in excess, so they take target out of solution: adding carriers raises the event rate
  but lowers the bound fraction.
- **Samples.** Simulated healthy and patient samples are drawn as Poisson numbers of events, each carrying
  a binomial number of bound targets, and the chance that a randomly chosen patient reads higher than a
  randomly chosen healthy control is computed with a normal approximation, which the page says is rough
  below about ten events. The time needed for a chance of 0.95 follows from the same formula.
- **Limits.** The only noise is counting noise, the sample is assumed to have reached equilibrium (which at pmol dm⁻³ can take many hours), and a target with many binding sites, such as an aggregate, is treated as a single site. Every healthy sample has the same true bound fraction, and
  so does every patient, which real people do not.

The motivating data are the α-synuclein measurements in cerebrospinal fluid [8], where the fraction of
carrier events with a subpeak separates patients with Parkinson's disease from healthy controls, using the
carrier approach introduced in [9].

## Comparing, recording, and accessibility

- **Pin this histogram** (N1.1) and **Pin this curve** (N1.2) keep the present result on the chart while you
  change a setting, so the effect of the change is seen directly. In N1.1 the pinned histogram is scaled to the
  same number of events as the live one.
- **Download events (CSV)** (N1.1) and **Download samples (CSV)** (N1.2) save the data on screen, with the
  settings in the first lines, for analysis in a spreadsheet.
- A short spoken summary of the main readouts is announced to screen readers once the settings stop changing.
  Every control can be reached from the keyboard, every information button has a 28 px touch target, and the
  colours of the two species are backed by a marker shape and a hatch.

## Tooltips and glossary

Every control, readout, chart element, and symbol in the arithmetic has an information button (i) or a dotted
underline. Hover over it, tab to it, or tap it, and a box says what the quantity is, its units and range, and
whether it is something you set, computed, fixed in the model, assumed, or taken from a paper. Escape closes
the box. A glossary at the foot of each page lists every entry in one place, which is also useful on paper.

## Linking to a setting

Each demo has a **Copy link to this setting** button. The address it copies reopens the demo with the same
controls, so a slide or a message can point to a particular case. Presets can also be named directly:

| Demo | Examples |
|---|---|
| N1.1 | `n1-1-pore-counter.html#preset=pDNAB&view=slow`, `#preset=pTwo&view=long`, `#mol=dna&d=15&V=300` |
| N1.2 | `n1-2-event-statistics.html#preset=pMore`, `#preset=pShort&n=12` |

Presets in N1.1 are `pDef`, `pTwo`, `pFar`, `pDil`, `pSlow`, `pDNA`, `pDNAB`, `pDNA3`, and `pFold`. In N1.2 they are
`pDef`, `pWeak`, `pShort`, `pDil`, and `pMore`. Any control can be set after the preset (`d`, `L`, `V`, `a`,
`c`, `tau`, `B`, `salt`, `lpx` (persistence length in nm, 0 for the dsDNA value), `nf`, `nsig`, `occ`, `fold`, `mix`, `mol`, `view`, `win`, `orient`, `bind`, `posmode` (`measured` or `model`), and `wrule` (0, 40, or 100) in N1.1; `cc`,
`d`, `V`, `ch`, `cp`, `T`, `n`, and `band` in N1.2). Values outside a control's range are clamped, and
anything unrecognised is ignored.

## How well the peak finder works

Recovery of the secondary peaks the model put in, and false positives with no targets, over 30 s of simulated
recording at each setting (about 1,860 events, 750 peaks), at the paper-conditions settings otherwise:

| Bandwidth, noise | Peaks recovered | Events with a false peak, no targets | rms noise |
|---|---|---|---|
| 10 kHz, ×0.1 | 100 per cent | 4 of 1818 | 1.6 pA |
| 10 kHz, ×1 | 96 per cent | 4 of 1818 | 3.1 pA |
| 30 kHz, ×0.1 | 99 per cent | 4 of 1827 | 2.8 pA |
| 30 kHz, ×1 | 96 per cent | 4 of 1828 | 5.4 pA |
| 100 kHz, ×0.1 | 97 per cent | 0 of 1828 | 5.1 pA |
| 100 kHz, ×1 | 87 per cent | 0 of 1844 | 9.9 pA |

At 100 kHz with the default noise the DNA level (48 pA) is only 4.8σ, below the 7σ threshold, so an event is
caught only when noise or a peak crosses the threshold and a long event can be split in two; the page warns
when this happens.

## Checks that were run

- The conductance, the blockade, and the noise were recomputed independently in Python and compared with the
  values the pages display, to three significant figures, at the defaults and at the presets.
- The conductance reproduces σd for a zero-length pore and σπd²/4L for a long pore, and the blockade
  reproduces 1.5 times the excluded-volume fraction for a small sphere.
- The simulated noise matches the analytic rms at 1, 10, 50, and 100 kHz, and the live stream's event rate,
  detection fraction, and mean depth agree with the model library.
- Simulated carrier events reproduce the input positions, spreads, binding fractions, and folding fraction.
- The filter, noise, and detector of N1.1 were re-implemented from scratch in Python and compared with the
  page. The detected fraction agrees to within the statistical error at four settings (for example 0.707
  against 0.705 for short events through a slow filter, and 0.130 against 0.134 for very short events), and
  so do the mean measured depths.
- The Poisson and binomial samplers of N1.2 reproduce the exact mean and variance in every regime they use
  (exact inversion below 30 events, normal approximation above).
- An independent peak-finding analysis of simulated 9.1 kbp carrier events recovers the secondary peaks in
  98 to 100 per cent of events, at the positions that were put in (0.208, 0.550, and 0.974 against 0.21,
  0.55, and 0.98).
- A keyboard-only walk through both pages reaches every control with a visible focus ring, the keys 1, 2, and
  3 are ignored while a slider has focus, and on a phone the information buttons have a 28 px touch target.
- The chain generator was checked against polymer theory: the tangent correlation falls as exp(−s/l<sub>p</sub>)
  to within 0.01 up to 16 bonds, and the radius of gyration of the free chain is 224, 141, and 304 nm for
  persistence lengths of 51.7, 20, and 100 nm, against 225, 142, and 306 nm from the Benoit–Doty formula.
- The peak finder recovers 98 per cent of the 1357 peaks the model put into 3643 events, finds no peak when
  there are no targets, and, with 63 per cent folded events and the width rule off, reports spurious sites at
  fractional positions below 0.4 in 2149 folded events, as intended.
- The chain model's peak positions were fitted in Python and then checked against the page: over 40,000 model
  events the page gives 0.220 ± 0.084 and 0.544 ± 0.102 for the first two sites and 0.985 ± 0.011 for the end
  site, against 0.21 ± 0.07, 0.55 ± 0.11, and 0.98 ± 0.02 measured.
- In 8,000 simulated passages the animated bead reaches the pore at the moment its peak is drawn on the trace,
  to within 0.01 of the contour in the chain model and exactly in the measured mode.
- Both demos were stressed with 900 random and extreme settings (every control at its limits, every molecule,
  view, and binding mode) with no error and no NaN or infinite value on the page.
- A colour-contrast audit of every piece of text in both themes found two light-theme greys and a teal just
  under 4.5:1, which were darkened; the second species is also marked by a diamond marker and a hatched
  histogram bar, so the two species do not depend on colour alone.
- A 3 minute run at 30× kept the memory use flat (12.6 to 13.5 MB), and the demos work inside a frame, as in
  Canvas. Only Chromium was available for testing, so Firefox and Safari have not been checked.
- The polarity labels follow the charge: a positive protein runs towards the negative side and DNA the other way.
- For N1.2, a Monte Carlo run agrees with the analytic chance of separation (0.958 against 0.955 at the
  default).

These demos are teaching models. They are not analysis software and are not for clinical use.

## Files

| File | What it is |
|---|---|
| `index.html` | The landing page. |
| `n1-1-pore-counter.html` | N1.1. |
| `n1-2-event-statistics.html` | N1.2. |
| `javascript-test.html` | A page that tests whether scripts run where a demo is opened. |
| `OFL.txt` | The licence of the embedded typefaces. |

Each demo is one self-contained file with the fonts embedded, so any of them can be opened directly from
disk. Do not rename the files once links or QR codes point to them.

## Using them

- **In a lecture:** open the demo in a browser beside the slides and press F11. In N1.1, keys 1, 2, and 3
  switch between the slow motion, the live record, and the long record.
- **In Canvas:** scripts in uploaded files are blocked, so embed the published page in the HTML view of a
  page: `<iframe src="https://ivanov-ic.github.io/nanopore-demos/n1-1-pore-counter.html" width="100%" height="2200" title="The pore as a molecule counter"></iframe>`

## References

1. Kowalczyk SW, Grosberg AY, Rabin Y, Dekker C. Modeling the conductance and DNA blockade of solid-state
   nanopores. *Nanotechnology* **22**, 315101 (2011).
2. DeBlois RW, Bean CP. Counting and sizing of submicron particles by the resistive pulse technique.
   *Review of Scientific Instruments* **41**, 909 (1970).
3. Wanunu M, Morrison W, Rabin Y, Grosberg AY, Meller A. Electrostatic focusing of unlabelled DNA into
   nanoscale pores using a salt gradient. *Nature Nanotechnology* **5**, 160 (2010).
4. Grosberg AY, Rabin Y. DNA capture into a nanopore: interplay of diffusion and electrohydrodynamics.
   *Journal of Chemical Physics* **133**, 165102 (2010).
5. Ren R, Cai S, Fang X, et al. Multiplexed detection of viral antigen and RNA using nanopore sensing and
   encoded molecular probes. *Nature Communications* **14**, 7362 (2023). doi:10.1038/s41467-023-43004-9
6. Ren R, Cai S. Example data of the nanopore translocation experiments for [5]. Zenodo (2023).
   doi:10.5281/zenodo.8143395
7. Morrison JF. Kinetics of the reversible inhibition of enzyme-catalysed reactions by tight-binding
   inhibitors. *Biochimica et Biophysica Acta* **185**, 269 (1969).
8. Liu et al. *ACS Nano* **17**, 22999 (2023).
9. Sze Y, et al. *Nature Communications* **8**, 1552 (2017).
10. Shah et al. *Nano Letters* **24**, 4766 (2024), on conductance blockade models and their limits for thin membranes.
11. Odijk T. Polyelectrolytes near the rod limit. *Journal of Polymer Science: Polymer Physics Edition* **15**, 477 (1977).
12. Skolnick J, Fixman M. Electrostatic persistence length of a wormlike polyelectrolyte. *Macromolecules* **10**, 944 (1977).
13. Baumann CG, Smith SB, Bloomfield VA, Bustamante C. Ionic effects on the elasticity of single DNA molecules. *Proceedings of the National Academy of Sciences USA* **94**, 6185 (1997).
14. Benoit H, Doty P. Light scattering from non-Gaussian chains. *Journal of Physical Chemistry* **57**, 958 (1953).
15. Manning GS. Limiting laws and counterion condensation in polyelectrolyte solutions. *Journal of Chemical Physics* **51**, 924 (1969).
16. Sakaue T. Nonequilibrium dynamics of polymer translocation and straightening. *Physical Review E* **76**, 021803 (2007).
17. Rowghanian P, Grosberg AY. Force-driven polymer translocation through a nanopore: an old problem revisited. *Journal of Physical Chemistry B* **115**, 14127 (2011).

## How to cite

Ivanov AP. Nanopore interactive demos. Imperial College London, 2026.
https://ivanov-ic.github.io/nanopore-demos/

## Licence

The demos are © 2026 Aleksandar P. Ivanov, licensed under CC BY-NC-ND 4.0
(https://creativecommons.org/licenses/by-nc-nd/4.0/). The embedded typefaces, IBM Plex Sans, IBM Plex Mono,
and Source Serif 4, are under the SIL Open Font License 1.1 (`OFL.txt`).
