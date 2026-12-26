# Cloud Storage Security Hardening Framework

An academic AWS S3 security project combining STRIDE threat modeling, a hardening lab, and a comparison of baseline and hardened configurations.

**Status:** The report documents completed lab implementation and evaluation. The repository publishes research documents and supporting Markdown. Deployment scripts, policy exports, and automated tests are future deliverables.

[Revised project report](docs/Design%20and%20Evaluation%20of%20a%20Security%20Hardening%20Framework.pdf) · [Original proposal](docs/Proposal%20Cloud%20securitry.pdf) · [Editable report](docs/Cloud-Storage-Security-Framework-Revised.html) · [Roadmap](docs/roadmap.md)

## Project overview

The project examines an intentionally insecure Amazon S3 configuration and applies access restrictions, encryption configuration, versioning, and logging. STRIDE and OWASP Threat Dragon guide threat identification. The report uses NIST CSF 2.0 and the CIS AWS Foundations Benchmark as reference frameworks.

The report identifies 26 potential threats and describes practical work across IAM, S3, AWS KMS, and CloudTrail. GuardDuty could not be fully enabled because of account activation limitations. MFA and AWS Config are described as considered.

## Reported outcomes

| Area | Baseline described in report | Hardened state described in report |
| --- | --- | --- |
| Public access | Anonymous object retrieval allowed | Public-read policy removed and Block Public Access enabled |
| IAM permissions | Excessive permissions | Group policy limited to intended upload and retrieval operations |
| Encryption configuration | SSE-S3 | Default encryption changed to SSE-KMS |
| Versioning | Disabled | Enabled, with multiple object versions shown |
| Transport | No HTTPS-only policy described | Policy intended to deny HTTP requests |
| Logging | Logging absent | CloudTrail and S3 server access logging described |
| Detection | Unavailable | GuardDuty remained unimplemented |

These are report-based results. Sections 4–8 of the revised report explain the scope of the screenshots, scoring limitations, and outstanding validation.

## Evaluation

The report defines a project-specific Security Posture Score across four equally weighted domains, each scored from 0 to 2.

```text
SPS = (Identity & Access + Data Security + Monitoring + Detection) / 8 * 100
```

The reported score increased from **0% to 75%**. This is an author-defined implementation score. It does not establish NIST or CIS certification, a 75% reduction in risk, or complete control coverage. The rubric and individual scores require further justification, particularly because baseline SSE-S3 encryption was already present.

## Read the project

1. Start with the project report for the methodology, screenshots, implementation narrative, and evaluation.
2. Read Sections 7–8 for score interpretation, evidence limitations, and follow-up validation.
3. Review the roadmap for the work needed to reproduce the lab.

No installation is needed to read the project. There is currently no published scanner or deployment command.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
└── docs/
    ├── Design and Evaluation of a Security Hardening Framework.pdf
    ├── Cloud-Storage-Security-Framework-Revised.html
    ├── Proposal Cloud securitry.pdf
    ├── assessment-workflow.md
    └── roadmap.md
```

The revised PDF replaces the original report at its existing path to preserve links. The earlier version remains available in Git history. A self-contained HTML edition is provided for editing.

## Scope and limitations

The work covers a single AWS S3 lab. Generalization to other environments requires additional testing. The revised report corrects selected standards mappings against CIS AWS Foundations v6.0.0 and explains the limits of those mappings. The project has not undergone a compliance audit. Policy files, raw test outputs, and the Threat Dragon model are not currently published in the repository.

## Contributors

The report credits Group 4 members Buddhita C., Nithin N., Spoogmy A., and John D. I. The repository is maintained by [John Daniel](https://github.com/Jodan-jd).

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance. Distributed under the [MIT License](LICENSE).
