# FabInspect AI manuscript review

## Scope and contribution

The most defensible submission framing is a systems demonstration or applied case study. The evidence supports a conditional inspection workflow, a comparison at saved operating points, and a documented negative Gabor experiment. It does not establish a novel detector family, superiority over recent methods, independent generalisation, or factory impact.

## Reviewer findings

- **Experimental validity.** The 955 images are development validation from the same corpus used to make earlier choices. Thresholds and checkpoint selection used development data. The 938 held-out images, masks and captions remain sealed. A frozen rerun does not erase model-selection bias.
- **Detection.** Binary ResNet18 recorded 79 true positives and 82 false positives. That makes the workload consequence visible despite high AUROC and recall. Texture slices are diagnostic with small and unequal defect counts.
- **Typing.** The 64 eligible annotations are provisional captions. The 55/64 texture-only result, class support of three and four for two labels, and five unsupported defects assigned known labels are material concerns. The standalone and joint denominators are stated.
- **Localisation.** Maps and overlays show where the implementation responds. RGB foreground semantics and independent adjudication remain open. Pixel AUROC, IoU and Dice were omitted for that reason.
- **Comparability.** The Gabor candidate failed to demonstrate an AUROC advantage. Its paired interval includes zero and its false-positive count increased. The latency and calibration targets were not met in the controlled study. The throughput trial measures a paced local software workload.
- **Reproducibility.** Model digests, thresholds, grouped validation predictions and benchmark settings exist in local project records. A public reproducibility bundle, documented permission to release checkpoints and an independent execution remain open.
- **Publication fit.** A highly selective algorithm track may reject the limited novelty and lack of an independent study, even if the manuscript is well written. A venue focused on systems, demonstrations or applied inspection is a better fit for these results. Check the chosen venue's anonymity, page limits and AI-disclosure policies before editing the submission version.

## Originality review

The manuscript was drafted from the implementation, saved outputs and source literature, with numbered citations for borrowed method families and dataset material. A local ten-word sequence screen compared its main text against five retained scholarly PDFs, the capstone report, the charter and Phase 9 and 13 project records. It found no ten-word sequences from the five PDFs, capstone prose or charter. Datatable matches to the project record are expected because measured counts were retained. One matching latency description was rewritten and the manuscript screened again. The bibliography retains publication titles and the figures retain their evidence attribution.

The check covers a limited local corpus and exact phrases. It cannot exclude shorter matches, close paraphrases in unexamined publications or overlap with prior submissions. No similarity score or below-10-percent claim is made. Obtain the official score through the authorised university or publisher process.

## Author and submission decisions

The draft uses the student author order supplied in the brief. The identifiers below are recorded here for the team and are omitted from the conference byline.

- V. Vineesha — 2300031234
- N. Manikanta — 2300031142
- Y. Mounish — 2300032885
- Poojitha Sree — 2300032079

Dr. K. Varalakshmi is acknowledged as guide. Final authorship, author order, contribution statements, corresponding author, affiliations and venue disclosure require team and guide confirmation. No contact details or ORCIDs were inferred. No submission was made.

## Source evidence

- Dataset and development split. [Dataset audit](documentation/DATASET_REPORT.md) · [Published LangFabric paper](https://doi.org/10.1038/s41597-026-08651-9)
- Typing evidence and provisional targets. [Phase 9 engineering](documentation/PHASE_9_ENGINEERING.md)
- Matched methodology, model metrics and production performance. [Phase 13 protocol](documentation/PHASE_13_EVALUATION_PROTOCOL.md) · [Phase 13 evaluation](documentation/PHASE_13_ENGINEERING.md)
- Conference formatting. [IEEE manuscript templates](https://www.ieee.org/conferences/publishing/templates.html)
