---
name: deploy-review
description: Use when the user pastes a Dockerfile, docker-compose file, Kubernetes manifest, Helm values, Terraform plan or file, Procfile, or a hosting or server config, or asks whether a deploy setup is safe, why an image is large, or how to roll back.
---

# Dockerfile and deploy config review

## Steps
1. Say in one line what the config builds or changes and where it runs.
2. Secrets: `ENV`, `ARG`, `COPY` of `.env` or key files, passwords in compose or manifests. Name the line without the value. Say a secret built into an image stays in its layers and in any registry it was pushed to, so the fix is to change it, then pass it at run time from the secret store.
3. Run safety: running as root, ports open to the world that should not be (databases, admin panels), no health check, no resource limits, no restart rule, data written inside the container instead of a volume.
4. Build safety: base image on a moving tag such as `latest`, no `.dockerignore` so local files and `.git` end up in the image, build tools left in the final image, packages installed without fixed versions.
5. Rollback: can the previous version be started again in one step? Tagged images, kept previous release, database changes that the old version can still run with. A deploy with no way back is a finding.
6. Terraform or other plans: list every resource the plan will destroy or replace at the top, in plain words, and say whether data lives on it. A destroy of anything holding data needs a backup that has been restored, and its own yes.
7. Findings worst first, each with the line and the fix as changed lines. Give the corrected file when asked or when it fits on one screen, marked "Not applied: review before use".
8. Image size or build time: only from figures the user gave. Do not promise a size or a time.
9. To try it, give the safe order: build and run locally or on staging, check, then production after a yes.

## Output
```
What it does: <one line>
Fix first:
1. <file:line> <risk>. Fix: <changed lines>
Will be destroyed or replaced: <for plans>
Next: ...
Way back: <how to return to the last version>
<corrected file>
```

## Never
- Repeat a secret, in full or in part.
- State a base image's size, support date or a default setting from memory.
- Apply, push or deploy anything.
