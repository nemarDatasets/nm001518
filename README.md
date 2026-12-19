[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001518-blue)](https://doi.org/10.82901/nemar.nm001518)

# Neural substrates for the encoding of the contextual tonal alternation: An fNIRS study of Mandarin third-tone sandhi in word production

[![Paper DOI](https://img.shields.io/badge/Paper%20DOI-10.1016%2Fj.bandl.2025.105636-blue)](https://doi.org/10.1016/j.bandl.2025.105636)

NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10.0, SNIRF). Please cite the original release.

## Original description (repository metadata, shortened)

tryme Executable 1. Prerequisites for Deployment Verify that version 9.3 (R2017b) of the MATLAB Runtime is installed. If the MATLAB Runtime is not installed, you can run the MATLAB Runtime installer. To find its location, enter >>mcrinstaller at the MATLAB prompt. Alternatively, download and [...]


## Citation and contact

Chen, Xiaocong. "Neural substrates for the encoding of the contextual tonal alternation: An fNIRS study of Mandarin third-tone sandhi in word production". https://osf.io/e2pka. This deposit is a BIDS conversion of that release.

## Source

- Repository: osf (osf:e2pka)
- Dataset DOI: https://doi.org/10.17605/osf.io/e2pka
- URL: https://osf.io/e2pka
- Creators (repository metadata): Chen, Xiaocong
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1016/j.bandl.2025.105636 (Neural substrates for the encoding of the contextual tonal alternation: An fNIRS study of Mandarin third-tone sandhi in word production)


## Licence and ethics status

- Licence recorded for this deposit: CC-BY-4.0.
- Ethics approvals recorded in `dataset_description.json`: "approved by the Human Subjects Ethics Sub-committee of The Hong Kong Polytechnic University (PolyU HK) (Application number: HSEARS20230403004) The Hong Kong Polytechnic University (PolyU HK) (Application number: HSEARS20230403004)".


## At a glance

- 48 participants (`sub-01` to `sub-52`, with `sub-02`, `sub-03`, `sub-39`, and `sub-42` absent in the upstream release); single-session layout (0 `ses-*` subdirectories); 48 `nirs` SNIRF recordings (`.snirf`, 1 per participant; total duration 48.2806 h [173,810.21 s], range 2,967.99-4,324.79 s per recording); task: `wordproduction`; 104 `NIRSCWAMPLITUDE` channels per recording (52 source-detector pairs x 2 wavelengths, 760 and 850 nm; 16 sources and 23 detectors [15 standard + 8 short-separation]); sampling frequency: 10.1725 Hz; device (sidecar): NIRx Medizintechnik GmbH NIRSport 2 (details in Conversion below).

## Contents of this copy

- Recordings converted: 48 of 48 selected (SNIRF `.snirf` files in the upstream release, 1 per subject under `sub-<label>/nirs/`); subjects: 48 (`participants.tsv`); sessions: single-session (no `ses-*` directories); total duration: 48.2806 h (173,810.21 s).
- fNIRS recording files found in the upstream OSF release, by format: `{'snirf': 48}` converted; duplicate representations of the same sessions as Homer `.nirs` and NIRx raw files (`.wl1`/`.wl2`/`.hdr`/`.tri`, configuration and calibration JSON), digitised optode points (`digpts.txt`), `probeInfo` `.mat`, stimuli, MRI/analysis files, and bundled MATLAB toolboxes with their example data were not converted and remain available from the upstream OSF repository (`https://osf.io/e2pka`).
- Tasks (BIDS task label): `wordproduction`.
- Device: NIRx Medizintechnik GmbH NIRSport 2 (`EasyCap`).
- Wavelengths (nm): 760; 850.
- Signal type: raw continuous-wave (CW) intensity (SNIRF `dataType 1`).
- Channel counts and BIDS channel types: 104 `NIRSCWAMPLITUDE` channels per recording (`min = 104`, `max = 104` in `*_channels.tsv`; `NIRSChannelCount = 104`, `NIRSSourceOptodeCount = 16`, `NIRSDetectorOptodeCount = 23` in `*_nirs.json`), corresponding to 52 source-detector pairs x 2 wavelengths (`760.0` nm: 52 channels; `850.0` nm: 52 channels), or `4,992` `NIRSCWAMPLITUDE` channel rows across all 48 recordings. `*_channels.tsv` `units` are `n/a` because the source SNIRF files do not declare a `dataUnit`.

## Participants

- `participants.tsv` lists the 48 converted subjects (`sub-01`, `sub-04`..`sub-38`, `sub-40`, `sub-41`, `sub-43`..`sub-52`). The upstream release has no per-subject demographic table, so only `participant_id` is given.

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli, and auxiliary groups unchanged). Only `/nirs/metaDataTags` was rewritten: `SubjectID` set to the BIDS label, `MeasurementDate` reduced to `1 January` of the recording year (`unknown` when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- No signal was filtered, resampled, cropped, or rescaled. Every output SNIRF was verified against its upstream source file for sample count, time vector, channel list, and event count.
- 48 of 48 converted SNIRF files open with `mne.io.read_raw_snirf` (MNE-Python).

## Optode positions

- Each `*_optodes.tsv` lists 39 optodes (`16` sources `S1`-`S16` and `23` detectors `D1`-`D23`) using the 3-D probe coordinates (`mm`, with anatomical landmarks) stored in the source SNIRF files without transformation. Per-subject digitised point files (`digpts.txt`) exist in the upstream OSF release but were not used.
- Raw `*_coordsystem.json` files record `NIRSCoordinateSystem = "Other"` (`NIRSCoordinateUnits = "mm"`). Landmark-based registration (`T2`) to `fsaverage` (`MNI305`) coordinates is provided separately under `derivatives/fnirs-montage/`.

## Events

- 28,389 events across all 48 `*_events.tsv` files (one `*_events.tsv` per recording) plus root `task-wordproduction_events.json`; `trial_type` preserves the numeric trigger codes stored as SNIRF stimulus names (`1`-`8`, `11`-`112`, `200`, `201`).
- Root `task-wordproduction_events.json` defines codes `11` (`T3 prime condition`), `12` (`T2 prime condition`), `13` (`control prime condition`), and `201` (`rest (start)`); meanings for the remaining numeric trigger codes (`1`-`8`, `14`-`112`, `200`) are not stated in the upstream source files (see the associated paper).

## Known gaps

- Subject codes `s02`, `s03`, `s39`, and `s42` have no archive in the upstream OSF release (52 participants attended the study and 48 were retained).

## Source data, conversion provenance and quality checks

- **Quality checks**: All 48 SNIRF recordings open with `mne.io.read_raw_snirf`, have identical channel layouts (`104` `NIRSCWAMPLITUDE` channels: `52` source-detector pairs x `2` wavelengths `760`/`850` nm; `16` sources, `23` detectors) sampled at `10.1725` Hz, and total `48.2806` hours (`0` corrupt, all-NaN, or all-flatline recordings). Automated QC output is stored under `derivatives/neuralreport/`.
- **Paper**: Not redistributed as PDF in this repository (licence/availability); cite https://doi.org/10.1016/j.bandl.2025.105636.

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control and feasibility report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`) covering all 48 subjects and 48 SNIRF recordings (`48.2806` hours, `104` channels per recording, `10.1725` Hz).
- `derivatives/fnirs-montage/`: Optode (`16` sources, `23` detectors) and channel (`104` channels across `52` source-detector pairs) coordinates mapped from the landmark-defined 3-D SNIRF probe geometry (`T2`) to `fsaverage` (`MNI305`) space.

## Paper and verification

- Paper: Xiaocong Chen (first author) (2025). Neural substrates for the encoding of the contextual tonal alternation: An fNIRS study of Mandarin third-tone sandhi in word production. Brain and Language. https://doi.org/10.1016/j.bandl.2025.105636
- Association with this dataset: confirmed (OSF record `10.17605/osf.io/e2pka` carries the paper title and supplementary materials; `N`: 52 attended, 48 retained / deposit: 48 `sub-*` directories, 48 `.snirf` recordings; task: phonologically primed picture naming of Mandarin T3 sandhi words / deposit `TaskName`: `wordproduction`; device: NIRx NIRSport 2, 10.17 Hz, 760/850 nm, 16 sources, 15 standard detectors + 8 short-separation detectors / deposit: NIRx Medizintechnik GmbH NIRSport 2, 10.1725 Hz, 16 sources, 23 detectors, 52 source-detector pairs = 104 dual-wavelength channels; author: Chen, Xiaocong, The Hong Kong Polytechnic University).
- No copy of the paper is included in this deposit: citation and short quotes only.
- Agrees (6): `device.make` (NIRx); `device.sampling_rate_hz` (10.17 Hz rounded in paper, 10.1725 Hz in SNIRF headers/sidecars); `device.wavelengths_nm` (760, 850); `placement.n_sources` (16); `placement.n_detectors` (23); `participants.n` (48).
- Filled in from the paper (4): `CapManufacturer = "EasyCap"` in `*_nirs.json` (48 files) (`doi:10.1016/j.bandl.2025.105636`, Apparatus and procedure, paragraph 43); `ManufacturersModelName = "NIRSport 2"` in `*_nirs.json` (48 files) (`doi:10.1016/j.bandl.2025.105636`, Apparatus and procedure, paragraph 43); `NIRSPlacementScheme` (`montage according to the 10-10 system, with reference to Cz, over bilateral frontal, bilateral temporal, bilateral inferior parietal (see README)`) in `*_nirs.json` (48 files) (`doi:10.1016/j.bandl.2025.105636`, Apparatus and procedure, paragraph 43); `EthicsApprovals` in `dataset_description.json` (`doi:10.1016/j.bandl.2025.105636`, Participants, paragraph 34).
- Stated by the paper, not in the BIDS metadata of this deposit (summarized here, not written into data or participant files) (11): `placement.sd_distance_mm` (30, 8); `placement.regions` (bilateral frontal, bilateral temporal, bilateral inferior parietal); `placement.digitized` (no); `device.short_separation` (yes); `device.n_short` (8); `device.short_distance_mm` (8); `participants.age_mean` (25.2); `participants.age_sd` (3.7); `participants.age_range` (19, 34); `participants.age_unit` (years); `participants.population` (adults).
- Channel-pair accounting: the paper reports 44 standard (long-separation) channels plus 8 short-separation channels (`doi:10.1016/j.bandl.2025.105636`, Apparatus and procedure, paragraph 43), which matches the deposited SNIRF files: 44 long-separation pairs (`88` channels) + 8 short-separation pairs (`16` channels) = 52 source-detector pairs (`104` dual-wavelength `NIRSCWAMPLITUDE` channels per recording in `*_channels.tsv` and `NIRSChannelCount = 104` in `*_nirs.json`). Four parietal long-separation pairs were subsequently excluded in the paper's statistical analysis due to source malfunction, while the deposited raw SNIRF files retain all 52 recorded pairs (`104` channels).
- Ethics (paper): "approved by the Human Subjects Ethics Sub-committee of The Hong Kong Polytechnic University (PolyU HK) (Application number: HSEARS20230403004)" "The Hong Kong Polytechnic University (PolyU HK) (Application number: HSEARS20230403004)" (doi:10.1016/j.bandl.2025.105636, Participants, paragraph 34); consent: "Participants were provided with informed written consent and paid for their participation.".
