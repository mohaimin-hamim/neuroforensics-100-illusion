# Data sources

This repository does not redistribute dataset files. Obtain them from the
original sources and respect their terms:

1. **CIC-MalMem-2022** — Canadian Institute for Cybersecurity,
   University of New Brunswick.
   https://www.unb.ca/cic/datasets/malmem-2022.html
   58,596 records (29,298 benign / 29,298 malware), 55 numeric VolMemLyzer
   features plus Class, Category, Filename.

2. **MemMal-D2024** — https://github.com/mpasco/MemMal-D2024
   58,168 records (29,298 benign / 28,870 malware) with year metadata
   (2006–2021) for malware samples.

Important: on the shared 52 modelling features, every MemMal-D2024 record
already appears in MalMem-2022. Do not pool them or use one as an external
test for the other without an exact-overlap audit. The deduplicated union
used in the manuscript has 58,027 rows.
