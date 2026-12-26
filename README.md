[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001703-blue)](https://doi.org/10.82901/nemar.nm001703)

# Chinese Semantic-Syntactic Violation ERP

## Source

Zenodo record https://zenodo.org/records/18362006, DOI 10.5281/zenodo.18362006 (version 1, published 2026-01-24, retrieved 2026-12-15)

Creative Commons Attribution 4.0 (CC-BY-4.0)

Creator Chaochen Chen (Tongji University)

This BIDS conversion covers all 13 participants and 15 recordings from the upstream Zenodo record.
No upstream files were omitted. The 45 BrainVision source files (`*.vhdr`/`*.eeg`/`*.vmrk`) were renamed
to BIDS naming conventions and placed in subject-level `eeg/` folders. Inside the text headers and marker
files, the file pointers were updated to the new names and recording timestamps, impedance measurement times, equipment serial numbers and local workspace paths were removed.

## Study description

This dataset investigates the N400 (semantic) and P600 (syntactic) event-related potential (ERP)
components elicited by violations in Chinese sentences.

**Participants**: 13 healthy, right-handed native Chinese speakers (11 male, 2 female), aged 22-26 years.
The author notes hardware issues for `sub-02` and advises excluding that participant prior to analysis
(see `participants.tsv`).

**Task** (`task-violation`): Sentences were presented word-by-word (400 ms/word, 100 ms blank interval).
Zenodo describes 64 trials per condition. The numbers in the trigger codes identify stimuli as follows.
- Correct sentences (`S1` marker)
- Semantic violations (`S2` marker)
- Syntactic violations (`S4` marker)

Response markers are `S7` (correct button press) and `S8` (incorrect button press)

The marker files also contain a fourth stimulus code, `S3` (826 events across the 15 recordings), whose meaning
the source does not document. It is kept under an explicit "not documented" label.
Two participants have two recordings each. The run labels distinguish those files within a participant.
Across both runs, `sub-01` has 60 correct,
58 semantic-violation and 56 syntactic-violation markers. All other participants have 64 per condition.

**EEG system**: Brain Products actiCHamp Plus, actiCAP slim/snap 64-channel cap,
international 10-20 system, 500 Hz (as stated in the source record). The recording headers identify the amplifier
as "actiCHamp (5001)" and give FCz as the online reference. The ground was a separate electrode (`Gnd`) whose scalp
position is not stated. AFz is a recorded EEG channel.

The release contains raw continuous EEG with the original FCz reference. Software filters were disabled.
The amplifier passband was DC to 140 Hz. Zenodo describes the preprocessing used for analysis.

## Event labels

| value | trial_type | description |
|-------|-----------|-------------|
| 1     | correct_sentence_critical_word | Critical word in a correct sentence |
| 2     | semantic_violation_critical_word | Critical word with semantic violation |
| 3     | stimulus_code_3_not_documented_upstream | Stimulus code whose meaning is not documented in the source (826 events) |
| 4     | syntactic_violation_critical_word | Critical word with syntactic violation |
| 7     | correct_button_press | Correct button press |
| 8     | incorrect_button_press | Incorrect button press |

The 6,592 stimulus and response rows use seconds from the first sample. BrainVision counts samples
from one, so each onset is (marker position − 1) / 500. A zero duration marks a trigger instant.
The 26 New Segment markers remain in the marker files and are excluded from the task tables.

Each recording has 63 BIDS channels (FCz, the online reference, is not stored as a channel, sampling rate 500 Hz as deposited).

## Quality report

`derivatives/neuralreport/` contains an automatically generated quality-control report covering file loading, metadata
and timeline checks. It does not assess signal quality or ERP effects.

## Ethics

Chen et al. (2026, https://doi.org/10.12677/csa.2026.165189) name their self-collected dataset
in [section 4.1, pp. 357–358](https://pdf.hanspub.org/csa_1544118.pdf#page=8). The
[declaration on p. 362](https://pdf.hanspub.org/csa_1544118.pdf#page=13) states the following.

> 本研究自采数据集的实验流程经上海养志康复医院伦理审查委员会批准(批准号：养志伦审字〔2023〕036 号)，所有受试者均签署知情同意书，研究遵循《赫尔辛基宣言》。

English translation (ours): "The experimental procedure for the self-collected dataset in this study was approved by the
Ethics Review Committee of Shanghai Yangzhi Rehabilitation Hospital (approval number: Yangzhi Lunshenzi [2023] No. 036);
all participants signed informed consent forms, and the study followed the Declaration of Helsinki."

The Zenodo creator and the first author indexed by [OpenAlex](https://openalex.org/W7162799832)
share ORCID [0009-0004-5297-6854](https://orcid.org/0009-0004-5297-6854). The paper uses the Zenodo title,
"Chinese Semantic-Syntactic Violation ERP", with the same amplifier, cap, sampling rate, markers, conditions and
planned trial counts. The paper reports 12 participants (10 male, 2 female, aged 22-26 years). The Zenodo release contains 13
(11 male, 2 female, aged 22-26 years). The paper does not explain the difference or cite the Zenodo record.
The declaration describes the study reported in the paper. Its coverage of all 13 released participants
cannot be confirmed from the paper alone.

## Citation

Chen, C. (2026). Chinese Semantic-Syntactic Violation ERP (Version 1) [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.18362006

Associated paper (in Chinese):
Chen, C., Ji, H., Bai, Z., & Li, J. (2026). MAML-Based Rapid Adaptation for Few-Shot Cross-Subject ERP Classification.
Computer Science and Application, 16(5), 350-364. https://doi.org/10.12677/csa.2026.165189
