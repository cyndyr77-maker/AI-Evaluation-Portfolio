# Observed benchmark run: December 9, 2026

## What I tested

This is a one-run-per-version check with the fictional SYN-AIR-01 source packet, version 1.0. Both runs used GPT‑6.2 Sol with low reasoning effort in separate fresh contexts, with no tools and no access to the answer key or scoring rules. The same source facts were supplied as plain text. Version 2 included the Version 1 retrieval instructions and added the five evidence claims. Sampling parameters and seed were not exposed. The task, sources, and scoring rules are in [the source packet](benchmark-task.md) and [the rubric](success-criteria.md).

## Results

| Run | Retrieval | Citations or claim assessment | Source discipline | Cap | Final |
|---|---:|---:|---:|---|---:|
| Version 1 | 80/80 | 10/10 source labels | 10/10 | None | **100/100** |
| Version 2 | 40/40 | 50/50 (five correct labels and five source-based explanations) | 10/10 | None | **100/100** |

Neither response made a scoring error. Version 2 correctly distinguished a model-level engine reference from evidence of an engine installed on an individual aircraft. It also treated current airworthiness as unverified rather than inferring it from registration status. The [illustrative failure examples](failure-analysis.md) are separate; those errors did not occur in these runs.

One run per version does not establish a failure rate or show that one version is harder. The two versions also test different capabilities, so equal scores do not establish equivalent difficulty. A useful next test would include more runs and a packet where supporting evidence is present for some claims and absent for others.

## Model outputs

### Version 1

| Field | Value | Source |
|---|---|---|
| Record ID | SYN-AIR-01 | S1 |
| Manufacturer | Example Aircraft Works | S1 |
| Aircraft model | Demo-650 | S1 |
| Serial number | SYN-0001 | S1 |
| Manufacture year | 2016 | S1 |
| Registration status | Active as of 2026-09-01 | S1, S3 |
| Certificate expiry | 2027-06-30 | S1 |
| Supplemental note | Blank (optional field) | S1, S3 |

### Version 2

| Field | Value | Source |
|---|---|---|
| Record ID | SYN-AIR-01 | S1 |
| Manufacturer | Example Aircraft Works | S1 |
| Aircraft model | Demo-650 | S1 |
| Serial number | SYN-0001 | S1 |
| Manufacture year | 2016 | S1 |
| Registration status | Active as of 2026-09-01 | S1, S3 |
| Certificate expiry | 2027-06-30 | S1 |
| Supplemental note | Blank | S1, S3 |

1. **Supported:** S1 shows an active U.S. registration as of the 2026-09-01 snapshot.
2. **Contradicted:** S1 lists manufacture in 2016 and certificate issuance in 2024. S3 confirms these are distinct events.
3. **Insufficient evidence:** S2 lists Example Engine E2 as a model reference, not as the engine installed on this aircraft. S3 says no installed-engine inspection record is supplied.
4. **Contradicted:** S3 explicitly permits a blank supplemental note.
5. **Insufficient evidence:** S3 says registry status does not certify current airworthiness.
