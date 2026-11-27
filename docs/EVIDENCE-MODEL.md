# Engineering evidence model

| Claim to evidence | Useful records | What the records do not prove alone |
|---|---|---|
| Who authored a change | Git commits, verified signatures, PRs, issue links, review history | Legal ownership or originality |
| Why a design was chosen | ADRs, requirements, threat models, review decisions | That the design is safe or patentable |
| What was tested | CI run, test reports, coverage, static analysis | Absence of defects or vulnerabilities |
| What dependencies shipped | Release SBOM, lockfiles, package manifests | Licence compatibility or legal clearance |
| What was released | Tag, release notes, artifact digest, provenance | That production runs that artifact |
| What reached production | Deployment record, environment logs, telemetry | That deployment was authorized unless approval is recorded |
| Who owns the IP | Signed assignment/licence, employment or contractor agreement, contribution terms | Ownership of third-party materials or rights not covered by the agreement |
| Operational control | Runbooks, incident records, restore tests, access reviews | Resilience unless recovery is tested |

Use this evidence model in due diligence, procurement and service reviews. State gaps honestly. Do not represent automated scans as a legal opinion or a passing pipeline as a security certification.
