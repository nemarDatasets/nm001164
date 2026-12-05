[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001164-blue)](https://doi.org/10.82901/nemar.nm001164)

# AASD: An Open Non-Invasive EEG Dataset for Spontaneous Auditory Attention Switch Decoding

## What this dataset is

BIDS (raw) EEG dataset: AASD: An Open Non-Invasive EEG Dataset for Spontaneous Auditory Attention Switch Decoding. This deposit contains 18 participant(s); 18 EEG recording(s); task(s): attentionswitch. Source record: https://zenodo.org/doi/10.5281/zenodo.24460140.
The Auditory Attention Switching Dataset (AASD) provides a large-scale, open-access collection of electroencephalography (EEG) recordings designed to investigate spontaneous auditory attention switching in natural listening environments. This dataset fills a critical gap in auditory brain–computer interface research by capturing neural dynamics during spontaneous attention switch rather than externally cued transitions. The AASD enables the study of natural auditory attention mechanisms and supports the development of robust neural decoding algorithms for real-world applications. Participants and Ethical Approval Eighteen healthy volunteers aged between 18 and 27 years participated in this study. All participants were native Mandarin speakers with normal hearing and no neurological or psychiatric history. The experimental procedures were reviewed and approved by the Ethical Review Board of the Southern University of Science and Technology (Approval No. 2022DZX003). Each participant provided written informed consent and explicitly agreed to the public sharing of their anonymized data. All personally identifiable information was removed to ensure complete data privacy. Experimental Design and Procedure Each participant completed 60 trials (60 s each) organized into six randomized attention-switching blocks of 10.

This BIDS dataset contains 18 recordings from 18 subject labels, 30.1 h of data in total (measured from the file headers).


## Citation and contact

Wang, Xuefei, Ding, Yuting, Ban, Yueting, Wang, Lei, Chen, Fei. "AASD: An Open Non-Invasive EEG Dataset for Spontaneous Auditory Attention Switch Decoding". https://zenodo.org/doi/10.5281/zenodo.24460140. This deposit is a BIDS conversion of that release (recordings rewritten as BrainVision float32; see What was converted).

## Source
Upstream record: AASD: An Open Non-Invasive EEG Dataset for Spontaneous Auditory Attention Switch Decoding, https://doi.org/10.5281/zenodo.24460140 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1038/s41597-026-07244-w
Participant count: the upstream record states that eighteen healthy volunteers took part; the 18 subject labels in this release come from the upstream file and folder names (one recording file per label), and no mapping of labels to people beyond that was added or inferred.

## What was converted
- Every recording file of the type above found in the upstream record, one BIDS recording per upstream file. Subject, session and run labels come from the upstream file and folder names; the task label comes from the upstream record (see the bullet on the task label below).
- The 18 upstream recording files (Neuroscan CNT) were read with `mne.io.read_raw_cnt` and rewritten as BrainVision files (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and mne-bids. Sampling rate, channel names and units come from the source files (calibrated µV stored in the CNT header); sampling rate(s) in this release: 500 Hz. Read back from the BrainVision files, the first and the last 30 000 samples of every recording agree with the source to float32 precision (largest relative difference 5.5e-08).
- No filtering, resampling, re-referencing or channel removal was applied here. Channels typed other than EEG (from their names): EMG (EMG), HEO (EOG), Trigger (TRIG), VEO (EOG); all other channels are typed EEG.
- Recording dates and subject fields were removed from the headers. Electrode coordinates that the file readers derive from default layouts are not included.
- 9634 event markers stored in the source files are written to `events.tsv` and the `.vmrk` files.
- The file names carry no task name; the task label `attentionswitch` was taken from the upstream record text ("six randomized attention-switching blocks"), because the file names carry no task name.

## What was left out
Everything in the upstream record that is not one of the recording files above (see the record for its file list). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars; signal values were carried over to float32 as described in What was converted. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The experimental procedures were reviewed and approved by the Ethical Review Board of the Southern University of Science and Technology (Approval No. 2022DZX003).

## At a glance

- 18 participant(s); 18 EEG recording(s); task(s): attentionswitch; device (sidecar): Neuroscan; sampling 500.0 Hz (values carried over to float32; details in What was converted).
