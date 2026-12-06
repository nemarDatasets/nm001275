[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001275-blue)](https://doi.org/10.82901/nemar.nm001275)

# Mobile Brain-Body Imaging (MoBI) dual-tasking datasets (response inhibition while walking): Young adults

Raw 64-channel BioSemi ActiveTwo (`2048 Hz`) Mobile Brain-Body Imaging (MoBI) EEG dataset from 34 young adults performing a 1-back visual Go/NoGo response inhibition task while sitting and walking on a treadmill (Patelaki et al., 2023, *NeuroImage*, doi:10.1016/j.neuroimage.2023.120098), curated from Dryad doi:10.5061/dryad.mgqnk9947 (`CC0-1.0`).

## Scope & Provenance
- **34 participants** (`sub-010705001`..`sub-010705102`, **31.7434 hours** total across 34 continuous `.set`/`.fdt` EEGLAB recordings).
- Raw `.fdt` sample binaries (`EEGstruct_Raw/*.fdt`) are preserved bit-identically (`64` BioSemi A1-A32 / B1-B32 channels, `2048 Hz`, `60 Hz` US mains, `CMS/DRL` common-mode reference).
- Associated older-adult cohort is deposited upstream at Dryad `doi:10.5061/dryad.xsj3tx9nb`; 7 of the 34 young adults (`sub-010705001`, `sub-010705002`, `sub-010705004`, `sub-010705005`, `sub-010705020`, `sub-010705039`, `sub-010705041`) also completed the companion 2-back record (`doi:10.5061/dryad.n2z34tn3d`), and 26 of the 34 are analyzed in Patelaki et al. (`doi:10.1093/cercor/bhac227`). Synchronized motion capture (`LSLData/*.mat`) and raw Presentation text logs remain upstream at `doi:10.5061/dryad.mgqnk9947`.
- Automated signal/header QC summary and sanitized SVG report are included under `derivatives/neuralreport/`.

## De-identification
- Scrubbed local Windows workstation paths (`EEG.filepath`, `EEG.etc.desc.location_measurement.locationfile`) and acquisition host/network identifiers (`EEG.etc.info.{hostname,source_id,uid,v4address,v6address}`) from `.set` MAT headers while leaving raw `.fdt` sample data untouched.
- Set `acq_time='n/a'` in all `*_scans.tsv` files.

## Ethics
From doi:10.1016/j.neuroimage.2023.120098 (Sec. 2.1 Participants): "All participants provided written informed consent, reported no diagnosed neurological disorders, no recent head injuries, and normal or corrected-to-normal vision. The Institutional Review Board of the University of Rochester approved the experimental procedures (STUDY00001952). All procedures were compliant with the principles laid out in the Declaration of Helsinki for the responsible conduct of research. Participants were paid the lab-standard hourly rate for time spent in the lab."
