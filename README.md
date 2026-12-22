# Automated Azure Cloud Security Posture Management

![Azure Security Posture — reference architecture](docs/engineering-architecture.svg)

[Engineering design notes](docs/engineering-notes.md) · [Repository files](https://github.com/yeshpal-devops/azure-cloud-security-posture)

**Portfolio reference lab · standalone repository · sandbox only**

Offline policy evaluation of a sanitized Azure Resource Graph-style JSON inventory. The program reports pass, fail and unknown separately. Missing evidence is not treated as safe.

```bash
python -m unittest -v
python audit.py sample-inventory.json
python audit.py sample-inventory.json --fail-on-findings
```

The synthetic sample intentionally has failures and unknown values. Supported checks: storage public network, shared key and blob access; Key Vault network and purge protection; ACR public network and admin account; AKS private-cluster setting. These are selected configuration checks, not a complete Azure security assessment. A failed control requires context and owner review; public access can be intentional. The CLI reads local files only, does not query Azure, alter resources, or process secrets. Export only minimal resource metadata from an authorized sandbox; never publish actual tenant inventory.

Next: read-only managed-identity collector, policy exemptions, change detection, owner workflow, diagnostic coverage and Defender integration.

## Engineering scope

**Problem addressed:** Configuration posture reporting.

**Technical flow:** Synthetic inventory → policy evaluation → pass / fail / unknown → owner review.

**Verification target:** Tests cover findings and missing evidence; no Azure resource mutation.

## Repository layout

- `docs/engineering-architecture.svg` — architecture visual.
- `docs/engineering-notes.md` — design, boundaries and verification.
- `audit.py`
- `sample-inventory.json`
- `test_audit.py`
- `.github/workflows/verify.yml` — validation-only CI, no cloud credentials or deployment.
- `SECURITY.md` — safe use and reporting guidance.

## Reproduce the checks

From the repository root:

```bash
python -m unittest -v
```

The CI workflow is intended to run the same validation on pushes and pull requests. A configured workflow is not evidence of a successful run. See the Actions tab for actual results. These files are portfolio lab material, not a claim of customer delivery, certification, or production experience.
