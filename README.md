<h1 align="center">Interpolate Bad Channels in Epoched MEG/EEG Data</h1>

<p align="center">
  Interpolates the channels marked as bad in epoched MEG/EEG data with MNE-Python Epochs.interpolate_bads.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.741"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.741-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Interpolates the channels marked as bad in epoched MEG/EEG data with MNE-Python Epochs.interpolate_bads.**

Reads MNE epochs from the `epo` input, spatially interpolates every channel listed in `info['bads']` with `epochs.interpolate_bads()` and saves the epochs, so that a full channel set is restored before averaging or source analysis. Only channels already marked bad in the input are interpolated; the App does not mark any channel itself. It writes a `product.json` message naming the interpolated channels.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/epochs` |
| **Outputs** | `neuro/meeg/mne/epochs` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 8 CPUs · 16 GB memory · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.741](https://doi.org/10.25663/brainlife.app.741) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `epo` | `neuro/meeg/mne/epochs` | yes | Epoched MEG/EEG data (`.fif`) with the bad channels marked in `info['bads']`. Channel positions are needed for spatial interpolation. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/epochs` | The input epochs with bad channels interpolated (`meg-epo.fif`). |

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.741](https://doi.org/10.25663/brainlife.app.741), choose the epoched data (`neuro/meeg/mne/epochs`, with its bad channels marked in `info['bads']`) as the `epo` input and press **Execute**. The interpolated epochs are saved to your project as `neuro/meeg/mne/epochs`, and the interpolation summary appears as the task's `product.json` message.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/); the App runs in the `brainlifemeeg/mne:1.12.1` image.

1. Clone this repository with its submodules:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/interpolate.git
   cd interpolate
   ```

2. Create `config.json` with the path to your epoched data:

   ```json
   {
       "epo": "/path/to/sub-01_task-example_epo.fif"
   }
   ```

3. Run `./main`. The interpolated epochs are written to `out_dir/meg-epo.fif` and the summary to `product.json`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `epo` | string | required | Path to the input epochs `.fif` file (set from the `epo` input on brainlife.io). If it is missing, the App writes a warning to `product.json` and exits. |

The App has no processing parameters: the channels to interpolate are exactly those already marked bad in the input epochs. The brainlife.io registration also declares an optional `bads` parameter, but the code does not read it; mark additional bad channels in the data before running this App.

## Technical Details

The input is read with `mne.read_epochs`. `epochs.interpolate_bads()` then spatially interpolates the channels in `info['bads']` using the method available for their channel type (e.g. spherical spline for EEG). The result is saved as `out_dir/meg-epo.fif`. If no channel is marked bad, the epochs are saved unchanged and `product.json` reports that there was nothing to interpolate; otherwise it reports the number and names of the interpolated channels.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Interpolate Bad Channels in Epoched MEG/EEG Data. brainlife.io App. [doi:10.25663/brainlife.app.741](https://doi.org/10.25663/brainlife.app.741)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Guiomar Niso (https://github.com/guiomar)
- Kamilya Salibayeva (https://github.com/KSalibay)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
