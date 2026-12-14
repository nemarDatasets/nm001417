[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001417-blue)](https://doi.org/10.82901/nemar.nm001417)

# Data from: Gesture encoding in human left precentral gyrus neuronal ensembles

## What this dataset is

This BIDS `ieeg` derivative dataset contains **8,249** pre-epoched and smoothed 20 ms binned intracortical neural trials recorded from left precentral gyrus Utah microelectrode arrays in two participants (`sub-T11` and `sub-T5`) enrolled in the BrainGate2 pilot clinical trial (NCT00912041), released on Dryad alongside Vargas-Irwin et al. (2025, *Communications Biology*, doi:10.1038/s42003-025-08557-z).

## Source and license

- **Upstream source**: https://datadryad.org/dataset/doi:10.5061/dryad.cvdncjtcq (`doi:10.5061/dryad.cvdncjtcq`, version `2`)
- **License**: `CC0-1.0`
- **Companion publication**: Vargas-Irwin, C. E., Hosman, T., Gusman, J. T., Pun, T. K., et al. (2025). *Gesture encoding in human left precentral gyrus neuronal ensembles*. Communications Biology, doi:10.1038/s42003-025-08557-z (preprint: doi:10.1101/2024.08.23.608325).

## Converted vs. omitted upstream files

- **Converted**: All 8 sessions from `Gesture_Encoding_processed_data.mat` (`dataMatOL` open-loop blocks and `dataMatCL` closed-loop blocks; 6 sessions for `sub-T11` on post-implant days 219, 227, 248, 854, 856, 861; 2 sessions for `sub-T5` on days 2084, 2255) were converted into 16 `IEEE_FLOAT_32` BrainVision `ieeg` recordings (`acq-openloop` and `acq-closedloop` per session, `50 Hz` / `20 ms` bins, concatenated 2.0 s epochs with `EpochLength=2.0`) and `*_events.tsv` encoding trial onset, `go_cue_onset`, `dendrogram_group`, `hand_laterality`, and `flexion_extension` across all `8,249` trials.
- **Omitted**: The original `.mat` and `.zip` containers and derived 15-D aligned latent embeddings (`UNI_C`) were omitted from the BIDS raw/derivative recording tree.

## Contents

- **Participants**: `2` (`sub-T11`, `sub-T5`; `age` and `sex` set to `n/a` in `participants.tsv` to protect clinical trial cohort privacy).
- **Sessions & recordings**: `8` sessions (`6` for `sub-T11`, `2` for `sub-T5`), `16` epoched BrainVision recordings (`8,249` trials x `2.0 s` = **4.5828 hours**).
- **Channels**: Task-modulated Utah-array neural features (`FEAT001`-`FEATnnn`, varying per session as released upstream) at `50 Hz`.

## Preprocessing & conversion

Upstream preprocessing computed 20 ms binned threshold crossings and 250-5,000 Hz spike-band power (8th-order IIR Butterworth), smoothed with a 200 ms Gaussian kernel, retained task-modulated features, and epoched trials into 100 bins (1.0 s pre-go + 1.0 s post-go). During BIDS conversion, each session's `dataMatOL` and `dataMatCL` 3D arrays were concatenated along time into `IEEE_FLOAT_32` BrainVision `.vhdr`/`.vmrk`/`.eeg` files with corresponding 2.0 s epoch events in `*_events.tsv`.

## Ethics

> This study was performed with permissions of U.S. Food and Drug Administration (Investigational Device Exemption #G090003; CAUTION: Investigational Device. Limited by Federal Law to Investigational Use) and the Institutional Review Boards of Massachusetts General Hospital, VA Providence Healthcare System, Brown University, and Stanford University.

Source: Vargas-Irwin et al. (2025), *Communications Biology*, doi:10.1038/s42003-025-08557-z.
