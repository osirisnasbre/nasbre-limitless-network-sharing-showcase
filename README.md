[Portfolio](https://github.com/osirisnasbre)  /  [Systems](https://github.com/users/osirisnasbre/projects/7)

# NASBRE & LIMITLESS — Network Sharing

A documentation and verification project for internet sharing between two Linux computers. It records what a maintainer would need to understand before rebuilding the connection after a configuration change.

A useful recovery plan has to answer two separate questions. Which settings were actually observed on each machine? Which of those settings have been shown to work together after a rebuild? The project keeps those questions separate throughout the documentation.

## Following the connection

The topology notes describe the two computers and their roles in the shared connection. Machine-specific records keep local settings separate from dependencies that involve both hosts. A reconstruction plan brings those records together in a proposed order, beginning with the operating system and continuing through host configuration, IPv4 sharing and failover checks.

An older record can describe a setup that worked at the time and still conflict with the most recent inspection. The documentation preserves those differences so a future maintainer knows which assumption to check first.

| Evidence | How to interpret it |
| --- | --- |
| Observed state | A record of what was present at inspection time |
| Historical configuration | A clue to earlier behavior that needs confirmation |
| Proposed recovery step | An action whose outcome remains unverified |
| Known gap | Missing evidence or an unresolved difference between records |

## What the staging checks prove

The verification script compares the file inventory with an explicit list of expected paths. A missing document and an unexpected extra file both cause a mismatch. It then checks SHA-256 digests against a manifest and verifies the syntax of the included shell scripts.

Those checks can detect a changed template or an incomplete handoff. They cannot establish whether a computer will regain connectivity, whether failover will work or whether a service can recover its previous data.

## Recovery status

**Full restoration and failover remain untested.** Some container configuration records still disagree. Persistent data, including databases and container volumes, requires separate, independently verified backups.

The work was staged separately from the running systems. Preparing the documentation did not change production services.

**Format** · Markdown, shell scripts, configuration templates and checksum manifests
