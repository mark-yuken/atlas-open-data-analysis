# ATLAS Open Data: worked notebooks

Z → μμ, H → ZZ* → 4ℓ and H → γγ with the 13 TeV ATLAS Open Data.

![Z peak fit, H → ZZ* → 4ℓ stacked plot, H → γγ signal-plus-background fit](docs/preview.png)

Run them in your browser, nothing to install: [![Open Find_the_Z in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mark-yuken/atlas-open-data-analysis/blob/main/Find_the_Z.ipynb) (Z → μμ, the quickest)

These are my worked copies of three tutorial notebooks from the [ATLAS Open Data notebook collection](https://github.com/atlas-outreach-data-tools/notebooks-collection-opendata) (`13-TeV-examples/uproot_python`). The tutorial text and most of the code are ATLAS's. What I added or changed is listed below. My answers to the tutorial questions are written inline in colour, mostly in Chinese.

这是我做过的三个 ATLAS 开放数据教程 notebook。教程正文和大部分代码来自 ATLAS 官方，我自己添加和修改的部分列在下面；对教程问题的回答直接写在 notebook 里（彩色文字，多为中文）。

## Notebooks

| Notebook | Physics | What I added or changed |
|---|---|---|
| [`Find_the_Z.ipynb`](Find_the_Z.ipynb)<br>[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mark-yuken/atlas-open-data-analysis/blob/main/Find_the_Z.ipynb) | Di-muon invariant mass and the Z peak | A Breit-Wigner plus linear-background fit to the 80–102 GeV window (`scipy.optimize.curve_fit`, √N errors) and a plot of the fit; answers to the hand calculations and concept questions |
| [`HZZAnalysis.ipynb`](HZZAnalysis.ipynb)<br>[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mark-yuken/atlas-open-data-analysis/blob/main/HZZAnalysis.ipynb) | H → ZZ* → 4ℓ: cuts, Monte Carlo weighting, stacked data/MC plot | Comments on the trigger, lepton-type and weighting steps; the printed per-file event counts now add up all batches of a file and tell data from MC by the sample key (the original test on the file name treated every file as data, because every URL contains `opendata`) |
| [`HyyAnalysis.ipynb`](HyyAnalysis.ipynb)<br>[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mark-yuken/atlas-open-data-analysis/blob/main/HyyAnalysis.ipynb) | H → γγ: photon selection, signal-plus-background fit | The barrel/end-cap transition cut now excludes 1.37 < \|η\| < 1.52 (in the version I started from, the inequality signs made the condition always true); background polynomial orders 2 to 5 compared; a second selection modelled on the 2018 ATLAS H → γγ measurement (tight isolation flag, \|η\| < 2.37, pT/mγγ > 0.35 and 0.25, 105 < mγγ < 160 GeV) |

`HyyAnalysis-Fit-Images/` holds the fit plots and screenshots that `HyyAnalysis.ipynb` refers to.

## Numbers currently stored in the notebooks

Read the status section before using any of these.

**Z → μμ.** Fitted peak position 90.69 ± 0.03 GeV and width parameter 5.05 ± 0.09 GeV, from half of the events in one `2muons` file (data15, period D). The uncertainties are those of the fit only. The width is that of the reconstructed peak, which includes the detector resolution, so it is not a measurement of the natural width of the Z (about 2.5 GeV).

**H → ZZ\* → 4ℓ.** With the full `exactly4lep` sample (36.6 fb⁻¹), the tutorial's own estimate over the three bins around the peak has N_sig = 29.3 and N_bg = 10.3, and its formula N_sig / √(N_bg + 0.3 N_bg²) gives 4.5.

**H → γγ.** Gaussian signal plus polynomial background, 36.1 fb⁻¹:

| Background order | Tutorial selection, η cut corrected: centre / FWHM (GeV), reduced χ² | 2018-style selection: centre / FWHM (GeV), reduced χ² |
|---:|---|---|
| 2 | 124.59 / 3.57, 1.28 (signal parameters bounded) | fit failed |
| 3 | 124.71 / 2.65, 1.04 | 124.76 / 2.55, 0.84 |
| 4 | 124.75 / 2.82, 0.93 | 124.73 / 2.59, 0.79 |
| 5 | 124.73 / 3.10, 0.93 | 124.72 / 2.47, 0.79 |

My working conclusion was that the 3rd-order polynomial is the best choice of background. I treat that as provisional, for the reason given below.

## Status

- The outputs saved in the notebooks come from interactive sessions in which some cells were run out of order, most visibly in `HyyAnalysis.ipynb`. The fit comparison depended on the state of the notebook, so the numbers above need to be regenerated with a clean "Restart and Run All" before anyone relies on them.
- All uncertainties are statistical or fit uncertainties. No systematic uncertainties are evaluated.
- This is tutorial-level work with open data released for education. It is not an ATLAS result.

## Running

Python 3.10. Each notebook starts with a cell that installs `atlasopenmagic` and the other requirements. The data are streamed over HTTPS from the CERN Open Data portal (release `2025e-13tev-beta`), so nothing is stored in this repository. `HyyAnalysis.ipynb` and `HZZAnalysis.ipynb` process the full samples and take a while.

## Licence and attribution

The notebooks are derived from [atlas-outreach-data-tools/notebooks-collection-opendata](https://github.com/atlas-outreach-data-tools/notebooks-collection-opendata), which is distributed under the European Union Public Licence v1.1. This repository is distributed under the same licence; see [`LICENSE`](LICENSE). The original notebooks were modified by me in August 2026 as described above.

Data: [ATLAS Open Data](https://opendata.atlas.cern), 13 TeV release for education.
