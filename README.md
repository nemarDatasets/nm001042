[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001042-blue)](https://doi.org/10.82901/nemar.nm001042)

# Data for: Synchronized multimodal dataset for central–autonomic coupling in meditation and rest

NEMAR BIDS-NIRS copy of a public data release (Zenodo v1, record 17735692, DOI 10.5281/zenodo.17735692), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release's session files hold deoxy- and oxyhemoglobin series (HbR/HbO) as output by the acquisition system, not light intensities.
- dataset_description.json therefore says DatasetType "derivative". The series are those of the release folder `original_data_and_metada` (the release also has separately filtered data, which are not used here).

## Processing applied before release (as described by the source)

- Quoted from About_dataset in the release: "Row 1 contains time in seconds; the sampling frequency for all rows is 250 Hz. Rows 2-17 (16 rows) correspond to fNIRS data recorded from the frontal region of the head. The fNIRS system consists of four clusters with two receivers (R1 and R2) and eight transmitters (T1-T8), forming measurement pairs R1:T1-T4 and R2:T5-T8. Eight rows represent the 8 channels of HbR (deoxygenated hemoglobin) - odd-numbered channels, and eight rows represent the 8 channels of HbO (oxygenated hemoglobin) - even-numbered channels."
- The release does not describe how HbR/HbO were computed from the optical signal, and gives no wavelengths. The Zenodo description says: "The release provides raw and minimally processed signals".


## Licence and ethics status (2026-12-01)

- Licence recorded for this deposit: CC-BY-4.0. Redistribution is permitted under the upstream CC-BY-4.0 license (Zenodo v1, 10.5281/zenodo.17735692). The full license text is in the file `LICENSE`.
- Ethics approval recorded in dataset_description.json (`EthicsApprovals`), quoted from section 5.1.4 of the thesis at http://hdl.handle.net/10084/156897: "Realizace studie probíhala v souladu s etickými zásadami výzkumu s lidskými subjekty. Studie byla schválena Etickou komisí, číslo jednací: VSB/24/129126 (viz příloha D - dokument o vyjádření etické komise)." (English: The study was carried out in accordance with the ethical principles of research on human subjects. The study was approved by the Ethics Committee, reference number VSB/24/129126 (see Appendix D - the Ethics Committee's opinion document).) The cohort correspondence between this deposit and that thesis is documented in the `## Ethics` section below. The same group's Results in Engineering paper is not quoted there, because it reports a different sample.


## At a glance

- 8 participant(s); 41 SNIRF recording(s); task(s): meditation; sampling 250.0 Hz (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- 41 recordings from 8 participants (sub-01 to sub-08; sub-05 has 6 runs, the others 5 each), 219.6 to 502.9 s each at 250 Hz, written as runs of the BIDS task `meditation` in the sorted order of the release's session folders. The Zenodo description speaks of 40 recordings (five sessions each); the release folder holds 41 session files.
- Session protocol (the Zenodo description; the recording durations above show that sessions vary in length): "1 min resting baseline, 3 min guided breathing meditation, and 1 min recovery". No events are converted (the release keeps phase markers in separate CSV files).
- Not included: EEG, pulse waveform, GSR, heart rate and questionnaire data of the release.

## Channels, optodes and units

- 16 series per recording: HbR and HbO for 8 transmitter-receiver pairs. Following the release's documentation, odd rows are HbR and even rows are HbO, and the pairs are R1:T1-T4 and R2:T5-T8; they are written with transmitters as sources S1-S8 and receivers as detectors D1-D2.
- The documentation does not say explicitly which pair each of the 16 rows belongs to; the converter assumed the rows run through T1 to T8 in order, two rows (HbR, HbO) per pair. This order is an assumption.
- optodes.tsv coordinates are n/a (the release shows the layout only as a figure). Units: not stated by the release; channels.tsv units are n/a.


## Citation and contact

Tereza Hrncirova, Martin Augustynek, Jan Kubicek, Juliana Alexandra Knocikova, Jana Bahrova, Tomas Zemcik, Malcik Malcik. "Synchronized multimodal dataset for central-autonomic coupling in meditation and rest". https://zenodo.org/records/17735692. This deposit is a signal-identical BIDS conversion of that release.

## Source and licence

- Repository: Zenodo, https://doi.org/10.5281/zenodo.17735692 ("Data for: Synchronized multimodal dataset for central-autonomic coupling in meditation and rest")
- Creators: Tereza Hrncirova, Martin Augustynek, Jan Kubicek, Juliana Alexandra Knocikova, Jana Bahrova, Tomas Zemcik, Malcik Malcik
- Licence stated by Zenodo: CC-BY-4.0

## Ethics

- The Zenodo record itself carries no ethics statement. The approval is documented in the thesis by Bc. Tereza Hrnčířová (VSB - Technical University of Ostrava, 2025; http://hdl.handle.net/10084/156897; file HRN0034_FEI_N0988A060001_2025.pdf). Section 5.1.4 ("Etické aspekty a bezpečnost účastníků") states, verbatim: "Realizace studie probíhala v souladu s etickými zásadami výzkumu s lidskými subjekty. Studie byla schválena Etickou komisí, číslo jednací: VSB/24/129126 (viz příloha D - dokument o vyjádření etické komise)." English translation: "The study was carried out in accordance with the ethical principles of research on human subjects. The study was approved by the Ethics Committee, reference number VSB/24/129126 (see Appendix D - the Ethics Committee's opinion document)." The thesis appendices E to G hold the consent form and the Ethics Committee statement. The thesis names prof. Ing. Martin Augustýnek, Ph.D. (Department of Cybernetics and Biomedical Engineering, FEI, VSB-TUO) as the ethics sponsor and applicant; he is also an author of this dataset.
- Cohort match between this deposit and the thesis. The thesis documents this exact Zenodo `17735692` cohort, not the separate *Results in Engineering* paper (doi:10.1016/j.rineng.2025.106481), which reports 14 participants:
  - Section 5.1.2 ("Detaily měření", pp. 69-70) reports 8 healthy adult participants (6 men, 2 women, about 25 years old), each measured at least 5 times ("minimálně 40 záznamů" overall). This deposit has 8 participants and 41 recordings (the Zenodo description says 40; the release folder holds 41 session files; see Contents above).
  - Each measurement is about 1 min baseline, 3 min guided breathing meditation (4-2-4-2 or 6-3-6-3 pattern), and about 1 min recovery. This matches the `1-3-1 min` protocol above.
  - The thesis records on a g.Nautilus device with 8 LED emitters and 2 photodetectors, giving 16 fNIRS channels at 250 Hz, in MATLAB/Simulink as a `35 x N` array with rows 2-17 for fNIRS. This matches the 16 fNIRS series and the 250 Hz rate of the release.
- The Results in Engineering paper cites the same committee approval, but its sentence is not quoted in `EthicsApprovals`, because it describes a different sample.
- A paper by the same group (doi:10.1016/j.rineng.2025.106481) cites the same committee approval, but reports a different sample (14 participants), so its sentence is not quoted in `EthicsApprovals`.

## Conversion notes

- Rows 2-17 of each session file were written to SNIRF as processed HbR/HbO (dataType 99999); values are unchanged (the source files contain no missing values).
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).

## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- Opening the 41 files with `mne.io.read_raw_snirf` or validating them with pysnirf2 was not re-run for this version; the data arrays are not changed from version 1.0.6.

## Directory layout

- `README`: this file.
- `LICENSE`: the official NEMAR CC-BY-4.0 license text (matches `License` in dataset_description.json).
- `CHANGES`: version history.
- `dataset_description.json`: BIDS dataset metadata, including `SourceDatasets` and `EthicsApprovals`.
- `participants.tsv`: the 8 participants (sub-01 to sub-08).
- `.bidsignore`, `.gitattributes`, `.gitignore`: repository and BIDS-ignore configuration.
- `.github/workflows/`: the CI workflows (BIDS validation, version check, PR merge).
- `.nemar/metadata.json`: NEMAR publication metadata.
- `derivatives/neuralreport/`: NeuralReport QC summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`).
- `sub-01/` to `sub-08/nirs/`: per subject, `sub-XX_coordsystem.json`, `sub-XX_optodes.tsv`, and for each run `sub-XX_task-meditation_run-NN_nirs.snirf`, `..._nirs.json` and `..._channels.tsv` (41 recordings in total: sub-05 has 6 runs, the others 5 each).

## Source archive and release version

Imported from Zenodo release v1 (DOI 10.5281/zenodo.17735692). Only the archive `original_data_and_metada.zip` was converted (HbR/HbO series, modality fNIRS/SNIRF). The separately filtered archive `processed_data.zip` was not used.
