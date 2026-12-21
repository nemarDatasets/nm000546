[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000546-blue)](https://doi.org/10.82901/nemar.nm000546)

# Yuri Kriel - PLoS article 1 data.xlsx

**Descriptive Study Title:** *The Effect of Active versus Passive Recovery Periods during High Intensity Intermittent Exercise on Local Tissue Oxygenation in 18 – 30 Year Old Sedentary Men* (Kriel et al., 2016, *PLOS ONE*, https://doi.org/10.1371/journal.pone.0163733).

Source: https://doi.org/10.6084/m9.figshare.3399220.v1 (Figshare v1, `CC-BY-4.0`). Author as listed by the Figshare v1 record: Yuri Kriel. The Figshare v1 record title (`Yuri Kriel - PLoS article 1 data.xlsx`) is used verbatim as `dataset_description.json` `Name` and the NEMAR catalog display title, while the descriptive study title is shown above and in the paper citation.

Forehead (prefrontal) deoxygenated-hemoglobin (`HHb`) change at 1-s resolution during exercise conditions, per subject.

This BIDS-NIRS conversion holds 36 recording(s) (`8.293889` header-measured hours) from 12 participant label(s). Dataset type: `derivative`.

## What the data are
- One recording per subject across the three cycle-ergometer conditions defined in Kriel et al. (2016, PLOS ONE, `doi:10.1371/journal.pone.0163733`):
  - `task-act` (`HIITACT`): high-intensity intermittent exercise (HIIT, four bouts) with active recovery periods between bouts.
  - `task-pass` (`HIITPASS`): HIIT (four bouts) with passive recovery periods between bouts.
  - `task-rec` (`REC`): active-recovery protocol with the four HIIT bouts replaced by passive rest periods.
- Values start at 0 in the source (change from the start); trailing empty cells are not copied.

## Conversion and omitted sheets/signals
- **Converted**: Per-subject 1-s prefrontal forehead columns from sheet `'NIRS FH (1sec)'` of `Yuri Kriel - PLoS article 1 data.xlsx` (`doi:10.6084/m9.figshare.3399220.v1`), converted to 36 SNIRF recordings (`12` subjects x `3` conditions). Numerical values were copied unchanged without filtering, resampling, or rescaling.
- **Omitted sheets and signals**: The source workbook contains six sheets (`'HR (1sec)'`, `'Power (1sec)'`, `'VO2 (5sec)'`, `'NIRS FH (1sec)'`, `'NIRS LVL (1sec)'`, `'NIRS GN (1sec)'`). Muscle NIRS sheets `'NIRS LVL (1sec)'` (left vastus lateralis) and `'NIRS GN (1sec)'` (medial gastrocnemius) were omitted because they measure skeletal muscle rather than brain tissue. Physiological/ergometric sheets `'HR (1sec)'` (heart rate), `'Power (1sec)'` (mechanical power), and `'VO2 (5sec)'` (oxygen uptake) were omitted because they are non-NIRS signals with different lengths/rates and unstated alignment to the NIRS columns. Workbook summary `MEAN` and `SD` columns and trailing blank spreadsheet cells were also omitted.

## Not stated by the source (left n/a, NaN or nominal)
- Unit of HHb change (`units` set to `n/a`).
- Device and wavelengths: `probe/wavelengths` is `[0, 0]`, a placeholder required by readers.
- Optode positions (`NaN`).

## Reading the files
These files hold HbR only. Released MNE (1.13.2) needs HbO and HbR together and cannot open them directly; `h5py` or `pysnirf2` read them directly.

## Ethics
Ethics statement, verbatim from Europe PMC full text `PMC5038964` (`doi:10.1371/journal.pone.0163733`, Methods / Ethics statement):

> This research project was approved by the human research ethics committee of the University of the Sunshine Coast (S/13/472). All participants received a research project information sheet before providing written informed consent.

## Citation and contact

Yuri Kriel (2016). "Yuri Kriel - PLoS article 1 data.xlsx". Figshare Dataset (version 1). https://doi.org/10.6084/m9.figshare.3399220.v1. Companion paper: "The Effect of Active versus Passive Recovery Periods during High Intensity Intermittent Exercise on Local Tissue Oxygenation in 18 – 30 Year Old Sedentary Men", *PLOS ONE*, https://doi.org/10.1371/journal.pone.0163733.

## Licence and ethics status (2026-12-14)

- Licence recorded for this deposit: `CC-BY-4.0` (matching the open licence stated by the Figshare v1 source record).
- Ethics approvals recorded in `dataset_description.json`: `This research project was approved by the human research ethics committee of the University of the Sunshine Coast (S/13/472). All participants received a research project information sheet before providing written informed consent.`

## At a glance

- 12 participant(s); 36 SNIRF recording(s); `8.293889` h; task(s): `act`, `pass`, `rec`; device (sidecar): `n/a`; 1 channel per recording (prefrontal HHb); sampling `1.0 Hz` (prefrontal sheet `'NIRS FH (1sec)'` copied unchanged).

## File Layout

- `dataset_description.json`: BIDS dataset metadata, authorship, license (`CC-BY-4.0`), ethics approval, and `SourceDatasets` provenance.
- `participants.tsv` and `participants.json`: Participant metadata for all 12 subjects (`sub-01` through `sub-12`).
- `LICENSE`: Official CC-BY-4.0 license text.
- `sub-<label>/sub-<label>_scans.tsv`: All 12 subject-level scan tables (`sub-01` through `sub-12`), each listing the 3 SNIRF recordings for that subject with `acq_time` set to `n/a`.
- `sub-<label>/nirs/`: Derivative fNIRS recordings in SNIRF format (`.snirf`) with accompanying `*_nirs.json` and `*_channels.tsv` sidecars (36 recordings total across 12 subjects, 1 channel per recording at 1.0 Hz; no `*_optodes.tsv`, `*_coordsystem.json`, or `*_events.tsv` files are present).
- `derivatives/neuralreport/`: Automated NeuralReport quality-control summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`) generated during curation, not part of the upstream Figshare release.
- `CHANGES`: Version history and conversion changelog.
- `.bidsignore`, `.gitattributes`, `.github/`, `.nemar/`: Repository configuration and validation metadata.
