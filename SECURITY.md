# Security policy

Report suspected vulnerabilities privately to the repository owner.
Do not post credentials, private keys, raw logs, personal data or
exploit details in public issues. Existing project-specific security,
validation and recovery documentation remains authoritative for its scope.

Use least privilege, isolated test fixtures, input validation,
independent verification and a reviewed rollback plan before changes.
A passing documentation or CI check is not proof of runtime security.
Keep unresolved findings and untested cases explicit. Public disclosure,
privilege expansion, merging and deployment require separate review.

## Laboratory scope

See [architecture](docs/ARCHITECTURE.md) and [validation](docs/VALIDATION.md).
Recorded results apply to the historical GNS3 laboratory and its tested
configuration, not a production network or a new runtime assessment.
Do not apply sample configurations to a live network without separate
review, validation and a recovery plan.
