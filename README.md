# Separable processes for live “in-person” and “zoom-like” faces

NEMAR copy of a public fNIRS data release measuring live in-person vs Zoom-like face processing, converted to BIDS-NIRS.

## Dataset type: derivative
- dataset_description.json says DatasetType "derivative" because the release holds oxygenated haemoglobin (HbO) and deoxygenated haemoglobin (HbR) concentration changes, not measured light intensities. Values are those of the release, unchanged.

## Original description (repository metadata)

Separable processes for live in-person and zoom-like faces - fNIRS study of 14 participants viewing live vs video faces.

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

- 14 participants; 83 SNIRF recordings; task experimental paradigm with live vs zoom-like faces; sampling rate as stated by release; device unspecified but fNIRS.

## Contents of this copy

- Recordings converted: 83 SNIRF recordings from 14 participants; total duration 4.444 h.
- Tasks: experimental face processing (live in-person vs zoom-like).
- BIDS channel types: NIRSCWHBO and NIRSCWHBR, 360 channels per recording? Actual channel counts from files reflect probe layout; units mM*cm (verified from SNIRF dataUnit and channels.tsv: mM.cm / mM*cm).

## Participants

- participants.tsv lists 14 participants (sub-01 to sub-14).

## Conversion

- Original CSV tables converted to SNIRF, hemoglobin concentration changes preserved unchanged, no filtering/resampling applied beyond what release already contains (see GeneratedBy).
- Channels.tsv units are mM*cm (as in files), 83 recordings total.

## Ethics

All participants provided written informed consent in accordance with guidelines approved by the Yale University Human Investigation Committee (HIC # 1501015178)

## License

CC0-1.0, see LICENSE file.

## What was left out

- Original Dryad archive contained 137 CSV files plus other metadata; of those, 83 signal tables were converted, 54 additional CSVs (EEGdata, datatable.csv, *_origin.csv, *_other.csv) and other supplementary files were left out as they are not fNIRS recordings but behavioral/other data tables; they remain available from Dryad DOI.
