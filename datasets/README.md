# NIM Studio — Tutorial Datasets

This repository hosts lightweight, fully synthetic example datasets for [NIM Studio](https://github.com/NIM-Studio/nim-studio), the Neuroinformatics Management Studio. The datasets are designed for hands-on tutorials, demonstrations and software development tests of research data organisation and management workflows.

Each tutorial dataset has a stable, numbered identifier. Additional use cases can be introduced independently without increasing the size of the application package.

## NIM_Synth_Tut_01

**Use case:** Organisation of a small, heterogeneous neuroimaging and clinical dataset into a Brain Imaging Data Structure (BIDS)-oriented architecture.

**Fixture version:** 0.1.0

NIM_Synth_Tut_01 is an original, procedurally generated **engineering and educational fixture**. It is not a subset of the full NIM-SYN synthetic neuroimaging research dataset and is not intended to reproduce neuroanatomy, disease-specific imaging changes, realistic MRI physics or clinical measurements. The two illustrative cohort labels are provided to support data organisation exercises, not to simulate validated healthy or Alzheimer's disease populations.

No human participant data, human MRI scans or external anatomical templates were used to generate this fixture.

### Dataset contents

The dataset represents 20 fictional participants, with two planned visits: baseline (BL) and 12-month follow-up (M12). Ten participants have an HC label and ten have an AD-like label. Clinical example records are available for the whole cohort; imaging is intentionally available for only four participants.

| Data type | Contents | Files or records |
| --- | --- | ---: |
| Participant information | Fictional identifiers, cohort labels, sites, ages and imaging availability | 20 participant records |
| Clinical examples | One illustrative synthetic score per participant and visit | 40 participant-visit records |
| T1-weighted MRI (T1w) | Two visits for four participants | 8 primary images |
| FLAIR MRI | Baseline for two participants | 2 primary images |
| Resting-state fMRI (BOLD) | Baseline for two participants | 2 primary images |
| Diffusion MRI (DWI) | Baseline for two participants | 2 primary images |
| Reverse phase-encoding EPI | Baseline for two participants | 2 primary images |
| Acquisition metadata | Minimal, intentionally incomplete JSON sidecars | 5 files |
| Diffusion gradients | b-values and b-vectors, including separated companions | 4 files |
| Intentional duplicates | One exact NIfTI copy and one exact clinical CSV copy | 2 duplicate files |

The source dataset contains **29 files**: 16 primary NIfTI images, one duplicate NIfTI image, five JSON files, four gradient files and three CSV files (one of which is a duplicate).

The NIfTI-1 images use tiny 16 × 16 × 16 voxel arrays with 4 mm isotropic spacing. Spatial phantoms and the limited multi-volume arrays are generated algorithmically and kept deliberately small for rapid fetching, inventorying and file operations. They are not designed for scientific image processing or clinical analysis. PET, EEG, MEG and MRS are not included in this use case.

### Source organisation

The source is intentionally **not BIDS organised**. It resembles the structure of heterogeneous research exports, where files may be grouped by modality, site, participant or acquisition rather than following one consistent naming convention.

Examples of deliberate irregularities include:

- Participant aliases and inconsistent identifier formatting.
- Different visit labels across folders and filenames.
- Modality-first and site-first folder hierarchies.
- Inconsistent sequence names and files with non-informative names.
- Missing or incomplete imaging metadata.
- Diffusion gradient files separated from their corresponding scans.
- Exact duplicate imaging and clinical files.
- Uneven modality and visit coverage.

The fixture is intended to let users practise inventorying source data, recognising naming and folder patterns, reviewing automatic proposals, resolving ambiguous cases, inspecting metadata, identifying duplicates and assessing a proposed BIDS-oriented structure.

### Archive structure

The current v0.1.0 distribution uses the legacy ZIP filename `nim-syn-lite-v0.1.0.zip`.

| Path | Purpose |
| --- | --- |
| `source/` | The unorganised tutorial input dataset. Select this directory for assessment. |
| `source/MRI_scans/` | Structural and FLAIR examples. |
| `source/Functional/` | Resting-state fMRI examples. |
| `source/Diffusion/` | Diffusion and reverse phase-encoding examples. |
| `source/Site_A/`, `source/Hospital_B/` | Alternative site-specific source hierarchies. |
| `source/Scanner_exports/` | Separated diffusion gradient files. |
| `source/Clinical files/` | Fictional participant and clinical tables. |
| `source/Backup/` | An intentional exact image duplicate. |
| `reference/` | Exercise reference material for checking results after assessment; not an input to BIDS Transformer. |
| `README.txt` | Brief description embedded in the archive. |

### Exercise key and data dictionary

The reference tables document the **intended** identities, visits and acquisition types established during procedural generation. They provide an answer key for reviewing tutorial results and evaluating software behaviour. They must not be used to construct automatic mapping proposals.

In the current v0.1.0 archive, reference files are stored separately from source files:

| Reference file | Purpose |
| --- | --- |
| `expected_imaging.tsv` | Intended primary image mappings and the duplicate-image example. |
| `coverage.tsv` | Expected imaging coverage for each participant and planned visit. |
| `issues.txt` | Known fixture limitations and exercise conditions. |

The expected imaging table contains the following fields:

| Field | Definition |
| --- | --- |
| `source_relative_path` | Original path relative to the `source/` directory. |
| `participant_id` | Intended canonical fictional participant identifier. |
| `session` | Intended session label (BL or M12). |
| `suffix` | Intended BIDS acquisition suffix. |
| `proposed_bids_path` | Illustrative expected target path for the primary image. |
| `status` | Whether the image is primary or an intentional exact duplicate. |

The key is a record of the generator's intent, **not** evidence that each identity, visit or modality can be recovered uniquely from the files. Some ambiguous filenames intentionally lack sufficient evidence for reliable automatic classification. The expected paths are naming examples, not certification of BIDS compliance. Missing metadata and unresolved acquisitions require human review; no correction or deletion should be inferred solely from the exercise key.

For an independent assessment, expose only `source/` to the mapping engine and consult the reference after generating and reviewing the proposal. Tuning a detector on this known fixture is useful for regression testing but does not establish accuracy on unseen datasets.

### Using the dataset in NIM Studio

1. Enable Tutorial Mode in the bottom-left sidebar of NIM Studio.
2. Allow NIM Studio to fetch or reuse the verified archive and create a separate local working copy.
3. Explore the software modules, including BIDS Transformer, Metadata Builder, Project Setup, Dataset Setup, Data Management and Duplicate Audit.
4. Assess the unorganised dataset, review the proposed mappings, resolve outstanding issues and perform a dry run before applying transformations to the tutorial working copy.
5. Turn Tutorial Mode off to return to the regular workspace.

The download is separate from the application package. An existing verified cache may be used on subsequent activations, and a fresh working copy is prepared for the tutorial. Tutorial Mode is not an operating-system sandbox: do not select real research data or production output folders while exercising file transformations.

### Versioning and integrity

The application currently expects the archive at the following versioned distribution location:

- Repository: `NIM-Studio/tutorial`
- Git tag: `nim-syn-lite-v0.1.0`
- Archive path: `datasets/nim-syn-lite-v0.1.0.zip`
- Archive size: 270,638 bytes
- SHA-256: `59d026789de28c41f0864e9943ceb20a9675bf1b68d1b08f2b4d6a7d955c0e20`

NIM Studio verifies the pinned SHA-256 before preparing the tutorial workspace. These are the distribution parameters for the existing version; the archive filename retains its previous name for application compatibility. Future releases should use new versioned assets and matching integrity information rather than overwrite an existing tagged archive.

### Scope and responsible use

NIM_Synth_Tut_01 is provided for software testing, education and demonstrations. It is not a clinical dataset, a validated simulation of disease mechanisms, a scientific benchmark of biological effects, or a substitute for research-grade neuroimaging data. A successful tutorial mapping does not establish BIDS compliance or readiness for downstream scientific analysis.

---

**NIM Studio:** [NIM-Studio/nim-studio](https://github.com/NIM-Studio/nim-studio)

**Tutorial collection:** [NIM-Studio/tutorial](https://github.com/NIM-Studio/tutorial)
