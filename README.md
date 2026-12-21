[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001512-blue)](https://doi.org/10.82901/nemar.nm001512)

# Separable processes for live “in-person” and “zoom-like” faces

NEMAR copy of a public fNIRS data release measuring live in-person vs Zoom-like face processing, converted to BIDS-NIRS.

## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. Values are those of the release, unchanged.

## Original description (repository metadata)

Separable processes for live in-person and zoom-like faces — dual-brain fNIRS hyperscanning study of 28 participants in 14 interacting dyads viewing live in-person vs video ("Zoom-like") faces.

## Citation and contact

Hirsch, Joy, et al. Separable processes for live in-person and zoom-like faces. Dryad DOI 10.5061/dryad.zpc866tct, associated paper doi:10.1162/imag_a_00027.

## Source

- Repository: Dryad, DOI 10.5061/dryad.zpc866tct, version 3
- URL: https://datadryad.org/dataset/doi:10.5061/dryad.zpc866tct
- Creators: Hirsch, Joy
- Licence: CC0-1.0

## Licence and ethics status (2026-12-15)

- Licence: CC0-1.0 (matching upstream).
- Ethics: All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC # 1501015178)

## At a glance

- **14 dyads (28 individual participants; 2 simultaneously recorded partners per dyad)**; 83 dual-brain SNIRF recordings; live in-person vs Zoom-like face-gaze paradigm; 30.303 Hz (30.3 Hz) sampling rate; Shimadzu LABNIRS continuous-wave fNIRS.

## Dyad scope and channel-to-partner mapping

- **Release IDs denote dyads (pairs), not single individuals:** Each BIDS subject directory (`sub-01` through `sub-14`) corresponds to one interacting dyad (2 participants) from the pinned Dryad v3 release (`doi:10.5061/dryad.zpc866tct`, 28 participants in 14 dyads).
- **Both partners are retained in every recording:** Every one of the 83 SNIRF files (5 runs for `sub-01`, 6 runs each for `sub-02`–`sub-14`) preserves the full simultaneous dual-brain Shimadzu LABNIRS export containing **both partners**. Each SNIRF has **360 total channels = 240 NIRS channels + 120 MISC channels**: the 240 NIRS channels are 120 `NIRSCWHBO` (HbO) and 120 `NIRSCWHBR` (HbR), matching `NIRSChannelCount: 240` in each `*_nirs.json` and the 240 signal channels in `derivatives/neuralreport/README.md`; the 120 MISC channels are HbT (`S1_D1 hbt`–`S120_D120 hbt`), matching `MiscChannelCount: 120`. Neither partner was dropped.
- **Channel mapping to anonymous partner roles:** Per the associated paper (Zhao et al., 2023, *Imaging Neuroscience*, `doi:10.1162/imag_a_00027`), each partner wore 40 emitters and 40 detectors yielding 60 acquisition channels per participant (120 optode channels per dyad):
  - **Partner A (anonymous partner 1):** optode channels `S1_D1` through `S60_D60` (source CSV `CH1`–`CH60`; `S1_D1 hbo`..`S60_D60 hbo`, `S1_D1 hbr`..`S60_D60 hbr`, and `S1_D1 hbt`..`S60_D60 hbt`).
  - **Partner B (anonymous partner 2):** optode channels `S61_D61` through `S120_D120` (source CSV `CH61`–`CH120`; `S61_D61 hbo`..`S120_D120 hbo`, `S61_D61 hbr`..`S120_D120 hbr`, and `S61_D61 hbt`..`S120_D120 hbt`).
  - Both partners within each dyad are anonymous; the upstream Dryad v3 fNIRS files do not assign individual demographic or identifying labels to Partner A vs Partner B (cohort-level composition reported in the study methods: 6 mixed-gender, 6 female-female, and 2 male-male pairs).

## Contents of this copy

- Recordings converted: 83 dual-brain SNIRF recordings across 14 dyads (28 individual participants); total duration 4.444 h.
- Tasks: experimental face processing (live in-person vs zoom-like: `facetoface`, `faceviewing`, `skype`, `zoomface`).
- BIDS channel types: 360 channels per recording = 240 NIRS channels + 120 MISC channels. The 240 NIRS channels are 120 `NIRSCWHBO` (`S1_D1 hbo`–`S120_D120 hbo`) and 120 `NIRSCWHBR` (`S1_D1 hbr`–`S120_D120 hbr`); the 120 MISC channels are HbT (`S1_D1 hbt`–`S120_D120 hbt`). Units `mM.cm` (`mM*cm`).

## Participants

- `participants.tsv` lists the 14 dyad IDs (`sub-01` to `sub-14`), with `entity_type = dyad` and `n_partners = 2` (28 individual participants total, 2 anonymous partners per dyad).

## Conversion

- Original CSV tables converted to SNIRF, hemoglobin concentration changes preserved unchanged, no filtering/resampling applied beyond what release already contains (see GeneratedBy).
- Channels.tsv units are mM*cm (as in files), 83 recordings total.

## Ethics

All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC # 1501015178)

## License

CC0-1.0, see LICENSE file.

## What was left out

- Original Dryad archive contained 137 CSV files plus other metadata; of those, 83 signal tables were converted, 54 additional CSVs (EEGdata, datatable.csv, *_origin.csv, *_other.csv) and other supplementary files were left out as they are not fNIRS recordings but behavioral/other data tables; they remain available from Dryad DOI.

## File Organization

Root directory:

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE` (CC0-1.0), `README.md`
- `task-facetoface_events.json`, `task-faceviewing_events.json`, `task-skype_events.json`, `task-zoomface_events.json` (event-code sidecars for the four tasks)
- `.bidsignore`, `.gitattributes`, `.gitignore`, `.github/workflows/` (three CI workflow files), `.nemar/metadata.json` (repository metadata)
- `derivatives/neuralreport/` (automated quality-control report; see its own `README.md`)

Subject directories `sub-01/` to `sub-14/` (one interacting dyad each). Each contains only a `nirs/` directory, with no `*_scans.tsv` at subject or `nirs/` level:

- `sub-XX_coordsystem.json` and `sub-XX_optodes.tsv`, one of each per subject
- For each task and run: `sub-XX_task-<task>[_run-<n>]_nirs.snirf` (the recording), `_nirs.json` (metadata), `_channels.tsv` (360 channels: 240 NIRS + 120 MISC), and `_events.tsv` (event onsets)
- `sub-01` has five recordings: `facetoface` runs 1–2, `skype`, and `zoomface` runs 1–2. `sub-02` to `sub-14` each have six `faceviewing` runs (runs 1–6).

`derivatives/neuralreport/` contains `README.md`, `dataset_description.json`, `report.html`, and `summary.json`.
