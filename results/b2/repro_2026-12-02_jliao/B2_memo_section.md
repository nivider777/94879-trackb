# B2 — Green but Broken

*Owner: Justin Liao. Reproduced from the unmodified starter kit on 2026-12-02 (Windows 11, Docker Desktop). All evidence is in `evidence/b2/`; step-by-step record in `B2_walkthrough.md`.*

## 1. Baseline and operational problem

With the base configuration and a trained model, the scorer worked: `GET /health` returned **200** `{"model_loaded": true}` and a real `POST /score` returned **200** `{"score": 6.514e-09, "spike": false}` (Fig. B2-1).

After applying the supplied override (`docker compose -f docker/compose.yaml -f docker/compose.b2-broken.yaml up -d --build scorer`), the container stayed **`Up (healthy)`** and `/health` still returned **200**, but every real scoring request failed with **503** `{"error": "model not loaded"}` (Fig. B2-2, `02_symptom.txt`). Infrastructure was green while the AI service was unusable.

We had already seen the same blind spot before applying any fault: right after `docker compose up`, before a model was trained, the scorer was `healthy` while `/health` reported `"model_loaded": false`.

![Fig. B2-2 — Symptom: healthy container, /health 200, /score 503](evidence/b2/screenshots/s06_symptom.png)

## 2. Diagnosis (evidence collected before changing anything)

| Question | Evidence | Finding |
|---|---|---|
| What did the service do at startup? | Container log (`03_investigation.txt`, Fig. B2-3) | `WARNING: no model found at /app/models/artifacts/model-b2-missing.pkl ... Starting anyway` |
| What configuration is in effect? | `docker compose ... config scorer` (Fig. B2-4) | Merged `MODEL_PATH` = `/app/models/artifacts/model-b2-missing.pkl`. The override replaced the base value `model.pkl`. |
| What does the running container see? | `docker exec scorer printenv` / `ls` (Fig. B2-5) | Env has the bad path. The mount works and **`model.pkl` (1,343 B) is present**. `model-b2-missing.pkl` does not exist. |
| What does Docker's healthcheck test? | `docker inspect` (Fig. B2-6) | `urlopen('http://localhost:8000/health')`. The last 5 probes were all `exit=0`. |
| What did real traffic get? | Same log | About 50 healthcheck probes `GET /health 200` from `127.0.0.1`, and one real `POST /score 503` from `172.18.0.1` (host) |

**Root cause:** a deployment-configuration fault. The override points `MODEL_PATH` to a file that does not exist. The model artifact, volume mount, image and code are all intact. The service is designed to *fail open*: it catches `FileNotFoundError`, logs a warning and serves without a model.

**Why it was green (symptom, not cause):** the healthcheck only tests **liveness**, meaning "Flask answers HTTP". `/health` always returns 200 and reports `model_loaded` only as an informational field, so the probe can never fail. Nothing tests **readiness**, meaning "this instance can produce a prediction".

## 3. Hypothesis and falsification

**H:** Scoring fails *only* because `MODEL_PATH` names a missing file. Restoring `MODEL_PATH=/app/models/artifacts/model.pkl`, with no change to code, image or model, will restore `/score` 200.

**Refuted if:** `/score` still fails after the path is corrected (that would point to a corrupt artifact, a mount problem or a code defect), or the startup log shows a different exception (for example, an unpickling or version error).

**Restart test:** restarting the scorer under the same configuration still returned **503** (`04_restart_test.txt`). The fault lives in declared configuration, so a restart, or an automatic restart policy, faithfully reproduces it.

## 4. Response (two bounded changes)

**(a) Repair, configuration only.** Redeploy with the base configuration (`docker compose -f docker/compose.yaml up -d --force-recreate scorer`), which sets the correct `MODEL_PATH`. Running the *original* code, `/score` returned **200** with a score identical to the baseline (`05_repair_config_only.txt`). **H survives.**

**(b) Hardening: separate liveness from readiness.** Both edits are marked `[B2 change]`.

- `scoring/score_service.py`: new `GET /ready`. It returns **200** only if the model is loaded **and** a fixed, known-valid *canary* input runs through the same `scaler.transform → predict_proba` path as `/score` and yields a probability in [0, 1]. Otherwise it returns **503** with a reason. `/health` is unchanged and remains the liveness check.
- `docker/compose.yaml`: the scorer healthcheck now probes `/ready` instead of `/health`. Because `urlopen` raises on 503, Docker's "healthy" now means "able to score".

**Alternatives rejected:** (1) Making `/health` itself return 503 mixes liveness with readiness. An orchestrator that restarts on liveness failure would then restart-loop on a configuration fault. (2) Exiting at startup when the model is missing (fail fast) is honest, but it produces a crash loop with no running service to diagnose.

## 5. Validation (same fault, before and after)

| # | Configuration | Code | Docker status | `/health` | `/ready` | `POST /score` | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | Base | original | healthy | 200 | — | **200** | Fig. B2-1 |
| 2 | **Broken override** | original | **healthy** (false green) | 200 | — | **503** | `02_symptom.txt` |
| 3 | Broken, restarted | original | healthy | — | — | 503 | `04_restart_test.txt` |
| 4 | Base (repair) | original | healthy | 200 | — | **200** | `05_repair_config_only.txt` |
| 5 | **Broken override** | **hardened** | **unhealthy** (FailingStreak 6, then 14) | 200 | **503** + reason | 503 | `06_hardened_with_broken_config.txt` |
| 6 | Base | **hardened** | healthy (FailingStreak 0) | 200 | **200** + canary | **200** | `07_hardened_with_fixed_config.txt` |

- **Rows 2 → 4:** changing only the configuration restores scoring, which confirms the diagnosis.
- **Rows 2 → 5:** the identical fault now registers as **unhealthy**, and `/ready` names the exact missing path: `{"ready": false, "reason": "model not loaded from /app/models/artifacts/model-b2-missing.pkl"}`.
- **Row 6:** the new check is not over-strict. A working service passes (`canary_score` 2.115e-05), and `/score` returns the same 6.514e-09 as the baseline.

![Fig. B2-7 — Hardened code + broken config: /health 200, /ready 503 with reason, /score 503](evidence/b2/screenshots/s12_endpoints.png)

## 6. Tradeoffs, limitations and recommendation

- **Detection delay.** The container turns `unhealthy` only after 5 consecutive failed probes at a 10 s interval. That is roughly 50–60 s after start (10 s start period plus 5 × 10 s). Faster detection would mean more frequent probes.
- **Compose makes the fault visible but does not block traffic.** Docker Compose does not route or drain on `unhealthy`. Blocking traffic needs a load balancer or an orchestrator readiness probe (for example, a Kubernetes `readinessProbe` on `/ready`, with `livenessProbe` kept on `/health`).
- **New failure mode if misused.** Wiring `/ready` to a restart policy would cause an endless restart loop on configuration faults, as the restart test showed. Restarts should stay tied to liveness (`/health`).
- **Too strict, too.** We saw this risk in practice: a partially pasted edit left the healthcheck pointing to a nonexistent `/ready`. That would have produced a 404, and the scorer would have been permanently unhealthy even with a working model. This is why we validated **both** directions (rows 5 and 6).
- **Canary ≠ correctness.** A passing canary shows the model *can* score, not that scores are *right*. A stale or wrong model still passes. That is B3's territory.
- **Cost and maintenance.** Each probe makes one `predict_proba` call on a logistic regression, which costs very little. A heavier model would need a cached readiness result. The canary input is hard-coded, so a feature-schema change will make `/ready` fail until the canary is updated. That is a deliberate but real coupling.

**Recommendation:** deploy `/ready` as the readiness gate and keep `/health` as liveness. In any environment with a router or orchestrator, send traffic only to instances whose `/ready` returns 200, and alert on `unhealthy`. Also validate `MODEL_PATH` at deploy time (for example, check that the file exists in CI or in a pre-deploy step), so this fault is caught before it ships rather than about 60 s after.

---

## Appendix B2: supporting figures

**Fig. B2-1. Baseline.** The scorer restarted after training: `/health` 200 `model_loaded: true`, `/score` 200.
![Fig. B2-1](evidence/b2/screenshots/s05_baseline_restart_health_score.png)

**Fig. B2-3. Startup log under the fault.** "no model found ... Starting anyway", then healthcheck probes `GET /health 200` every 10 s, and one real `POST /score 503`.
![Fig. B2-3a](evidence/b2/screenshots/s07_q1_logs_1.png)
![Fig. B2-3b](evidence/b2/screenshots/s07_q1_logs_2.png)

**Fig. B2-4. Effective merged configuration.** `MODEL_PATH` is overridden to `model-b2-missing.pkl`, and the scorer healthcheck calls `/health`.
![Fig. B2-4](evidence/b2/screenshots/s07_q2_effective_config.png)

**Fig. B2-5. Inside the running container.** The env has the bad path, and only `model.pkl` exists on the mount.
![Fig. B2-5](evidence/b2/screenshots/s07_q3_inside_container.png)

**Fig. B2-6. Docker healthcheck definition and last 5 probe results** (all `exit=0`).
![Fig. B2-6](evidence/b2/screenshots/s07_q4_healthcheck_probes.png)

**Fig. B2-8. Hardened code + broken config:** health status over time (`starting` → `unhealthy`).
![Fig. B2-8](evidence/b2/screenshots/s12_health_status.png)

**Fig. B2-9. Hardened code + fixed config:** `/health`, `/ready` and `/score` all 200.
![Fig. B2-9](evidence/b2/screenshots/s13_endpoints.png)
