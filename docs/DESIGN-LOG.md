# ACE CI/CD Lab - Design Log

This lab rebuilds, on a single Mac, the bank's ACE CI/CD design (**design document v1.3**),
so the team can see and test each part before the real implementation.
Each entry records **what** was done, **why**, the **design section** it follows,
and how the **lab differs from the bank**. Terminal output of every step is kept in
`~/ace-poc/lab-logs/step-NN.log`.

> Lab only: dummy application (`LabHelloAPI`), personal GitHub account, no bank code or data.

## Lab components

| Component | Lab | Design v1.3 |
|---|---|---|
| Application repo | `ace-lab-app` (branches `develop`, `main`) | 3, 4.1 |
| Configuration repo | `ace-lab-config` (branches `dev`, `qa`, `uat`) | 4.2 |
| Runner | `dew-mac-ace-lab`, labels `self-hosted, ace-lab` | 9.1 |
| ACE tooling | Docker image `ibmint13:13.0.9.0`, pinned by image ID | 9.2 |
| DEV server | container `ace-lab-dev`, admin `127.0.0.1:7610`, HTTP `7810` | 4.3 |
| QA server | container `ace-lab-qa`, admin `7611`, HTTP `7811` (stopped for now) | 4.3 |
| UAT server | container `ace-lab-uat`, admin `7612`, HTTP `7812` (stopped for now) | 4.3 |
| PROD | not in the lab: bank production release process | 7.3 |

---

## Log

### 2026-12-09 - L01: DEV, QA and UAT ACE servers
- **What:** three standalone integration servers in Docker (`ace-lab-dev/qa/uat`), ports bound to `127.0.0.1` only.
- **Why:** design 4.3 has three deploy targets; each environment must be separate.
- **Issue found:** first start failed with `BIP15366W ... requires a company name`.
  Fixed by adding `CALL_HOME_CUSTOMER_NAME`. Lesson: read `docker logs` first.
- **Lab vs bank:** admin security is inactive and the admin certificate is self-signed.
  The bank must enable admin security and use a trusted certificate.
- **Logs:** step-04 to step-08.

### 2026-12-09 - L02: Configuration repository
- **What:** private repo `ace-lab-config`, branches `dev`, `qa`, `uat`, file `LabHelloAPI.properties`.
  Values moved from the old `conf/overrides.properties` of the app repo.
- **Why:** design 4.2 - environment values are not in the application repository;
  one branch per environment; same keys, different values.
- **Lab vs bank:** same. CODEOWNERS on each environment branch still to be added.
- **Log:** step-12.

### 2026-12-09 - L03: Read-only token for the configuration repo
- **What:** fine-grained token (Contents: read-only, only `ace-lab-config`, 30 days),
  stored as secret `CONFIG_REPO_TOKEN` in `ace-lab-app`.
- **Why:** design 8 - the token that reads the configuration repository is one secret; least privilege.
- **Lab vs bank:** bank uses one organization secret available only to the ACE repositories.
- **Log:** step-15.

### 2026-12-09 - L04: Runner re-registration
- **What:** GitHub had deleted the runner registration after a long time offline; runner registered again.
- **Why:** jobs use `runs-on: [self-hosted, ace-lab]`; without an online runner they stay queued.
- **Lesson for the bank:** shared runners must be monitored (design 9 - runner pool and operations).
- **Log:** step-17.

### 2026-12-09 - L05: GitFlow and DEV auto deploy
- **What:**
  - Branch `feature/gitflow-dev-deploy` from `develop` (design 4.1).
  - `VERSION` file = `1.0.0` (design 4.4).
  - `conf/` removed from the app repo (values now in the config repo, design 4.2).
  - `pr.yml` - PR check: compile only, nothing published or deployed (design 5.1).
  - `build.yml` - on merge into `develop`: build ONE BAR with no environment values,
    publish it as pre-release `v<VERSION>-snapshot.<run>`, then deploy that same BAR to DEV
    with the `dev` values applied at deploy time (design 5.2, 5.3).
  - Docker network `ace-lab-net` so the ibmint container reaches `ace-lab-dev` by name.
- **Deploy steps (design 5.3):** download BAR and verify checksum, read properties from the
  `dev` branch of the config repo, `ibmint deploy --overrides-file`, check the application is
  running and returns `"environment":"DEV"`, record release, checksum and config commit.
- **Lab vs bank:**
  - `--insecure` (self-signed) instead of `--cacert <bank CA>`.
  - No admin credentials yet (bank: GitHub Environment secrets for each environment).
  - Workflows live in the app repo; the design keeps them in a central pipeline repository
    as reusable workflows - to be moved in a later step.
  - Branch protection without required approvals (single user); the bank requires one approval.
- **Logs:** step-13, step-18.

---

## Open items (next stages)
- Branch protection for `develop` and `main`.
- `release/*` flow, QA and UAT promotion with required reviewers (DevOps Round 3 items 1-5, 7).
- Rollback restoring BAR + configuration + shared library versions.
- Move workflows to a central pipeline repository (`ace-lab-pipelines`).
- Shared library repository with version validation.
- Code quality and security scanning (SonarQube feasibility).
