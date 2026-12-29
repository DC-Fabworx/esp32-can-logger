# Agent instructions

## Project continuity and delivery

For managed workshop tasks use the operator’s private project registry. Keep internal identifiers, customer evidence and local paths out of public commits.

Before rebuilding, resolve the exact project, software version and current record. Search existing products and source revisions. Reuse verified work when inputs, method and scope match. Keep maintained source in Git. Use the registered Drive folder for deliverables and publish one verified VS Code command when workstation execution is needed. Never fall back to Downloads or a personal folder. If the destination cannot be verified, report the gap.

Update the same current record with results, provenance, limitations and the next action. Keep required evidence intact. Use memory for scratch where possible. Remove only temporary files created and owned by this operation after verification. Do not create a new run, receipt folder or archive for an unchanged result. This guidance grants no additional access or release authority.

## Operator-managed Windows installations

For first-party workstation deployments, require an explicitly configured installation root (the operator's `LOCKEDIN_APPDATA_ROOT` environment binding or an equivalent `--appdata-root` / `-AppDataRoot` parameter). Use the existing component directory beneath that validated root. Reject missing or conflicting roots, traversal and reparse-point escapes. Keep maintained source, tests and non-secret installer templates in Git. Do not create duplicate runtime roots or couple installations to a temporary worktree. Follow the operator's private project registry for site-specific paths and approved exceptions; preserve vendor-managed state and credentials. Public builds and firmware-only workflows must remain portable and do not require a private workstation path.
