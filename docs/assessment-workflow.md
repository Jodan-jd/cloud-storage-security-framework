# Assessment evidence template

Use this template to make the reported lab reproducible. It does not record additional completed tests.

| Field | Record |
| --- | --- |
| Check ID and objective | A stable identifier and the requirement being tested |
| Framework mapping | Version, control ID, and justification |
| Environment | Region, resource scope, tool versions, and test identity |
| Expected behavior | Allowed and denied actions |
| Baseline evidence | Redacted configuration and request/response records |
| Change | Exact reviewed policy or configuration change |
| Hardened evidence | Repeated requests and resulting records |
| Score | Defined criterion, awarded value, and rationale |
| Limitations | Unassessed paths, assumptions, and residual risks |
| Recovery | Rollback and cleanup steps |

Use matching test contexts before and after the change. For transport enforcement, compare authorized requests differing in transport and account for other access restrictions. For logging, identify the event source, operation, resource, timestamp, and event category.

Keep a clear distinction between observed failures, unassessed checks, and controls that do not apply.
