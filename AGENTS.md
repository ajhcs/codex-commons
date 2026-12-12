# Codex Commons

Verify behavior against production API and product contracts. Keep evidence traceable and free of credentials, transcripts and private payloads.

Deployments on Plumbob, release pointers, migrations, native Apply and live historian actions require explicit scope and the [runbook](deploy/CONTINUOUS_DOGFOOD_RUNBOOK.md). Package reviewed reproducible inputs. Preview with isolated services on a free loopback port.

Use `go.mod`, [README checks](README.md) and governance tests for operational work. Follow `web/AGENTS.md` for web changes.

Preserve every pre-existing tracked and untracked change. Record status, diff, HEAD and upstream before editing. Avoid destructive cleanup and broad staging. Obtain explicit authorization for staging, commits, pushes, deployment and activation.

Before operational work, consult the applicable notes in `/home/plumbob/.codex/memories/plumbob-server/`. Check `ss -tlnp` before binding. Listeners, live service and infrastructure changes require an authorized plan. Keep live data and services untouched during documentation work. Keep release inputs tracked, isolated and reproducible. Run `sh ops/test-governance.sh` and `git diff --check` for governance changes.
