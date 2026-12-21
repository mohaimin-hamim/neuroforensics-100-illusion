# Cover Letter Draft — Computers & Security (খসড়া, পাঠানো হয়নি)

Dear Editor,

We submit our manuscript, "NeuroForensics and the 100% Illusion: Machine
Learning, Deep Learning, and Environment Bias in Memory-Based Malware
Detection," for consideration in *Computers & Security*.

Memory-based malware detectors routinely report 99–100% accuracy on public
volatile-memory benchmarks. Our paper asks whether such scores show that a
model has learned to recognise malware, or that the benchmark is separable
for unrelated reasons. Auditing CIC-MalMem-2022 and MemMal-D2024 under a
leakage-free protocol, we show that (i) MemMal-D2024 is entirely contained
within MalMem-2022 on the shared feature space, invalidating cross-dataset
validation between them; (ii) nine models from logistic regression to a
CNN–BiLSTM–attention network saturate the deduplicated benchmark even after
deduplication, group-aware splitting, unseen-family and temporal tests;
and (iii) removing the twenty most predictive features or any whole plugin
group barely changes accuracy — the signal is redundantly spread across
features, consistent with collection-environment bias. We propose an honest
evaluation protocol and reporting standards for this research area.

We believe the work fits the journal's scope on the security of machine
learning systems and the validity of security benchmarks, and that its
findings matter to every researcher reporting perfect detection scores.

This manuscript is original, has not been published previously, and is not
under consideration elsewhere. All authors have approved the submission.
[Confirm with co-author and supervisor before sending.]

Sincerely,
Md. Abdul Mohaimin Ha Mim (corresponding author)
Department of Computer Science and Engineering, Southeast University,
Dhaka, Bangladesh
contact.mohaimin@gmail.com · ORCID 0009-0002-6154-4004
