# B2 Green but Broken: step-by-step reproduction from the original starter kit

*Justin Liao, 2026-12-02. Windows 11, PowerShell 5.1, Docker Desktop, Python 3.12.16 (host).*
*Practice folder: `C:\Master Programs - CMU\AIM_2026\94879-trackb-b2-practice`, unpacked from the unmodified `94879-trackb-starter-kit.zip`.*
*Evidence files: `evidence/b2/*.txt`. Screenshots: `evidence/b2/screenshots/`. Container timestamps are UTC (local time + 5 h).*

Summary of results: see the validation table in `B2_memo_section.md`.

---

## Step 0: Stop the team's stack

Both the team folder and this practice folder use the same container names (`broker`, `mlflow`, `scorer`) and the same ports (9092, 5001, 8000), so only one stack can run at a time. From the team folder:

```powershell
docker compose -f docker/compose.yaml down
```

No `-v` flag, so the MLflow volume is kept. The team stack can be restored later with `up -d --build`.

## Step 1: Unpack the original starter kit

```powershell
Expand-Archive "C:\Master Programs - CMU\AIM_2026\Courses\Fall 2026\94-879 D2 - Fundamentals of Operationalizing AI\Project\94879-trackb-starter-kit.zip" "C:\Master Programs - CMU\AIM_2026\94879-trackb-b2-practice"
cd "C:\Master Programs - CMU\AIM_2026\94879-trackb-b2-practice"
Get-ChildItem -Force .\94879-trackb-starter-kit | Move-Item -Destination .
Remove-Item .\94879-trackb-starter-kit
copy .env.example .env
```

The zip's top folder has the same name as the team folder, so it was unpacked into a separately named folder and then flattened.

```
Mode   LastWriteTime        Length Name
d----- 12/2/2026  5:42 AM          data
d----- 12/2/2026  5:42 AM          docker
d----- 12/2/2026  5:42 AM          features
d----- 12/2/2026  5:42 AM          models
d----- 12/2/2026  5:42 AM          monitoring
d----- 12/2/2026  5:42 AM          scoring
d----- 12/2/2026  5:42 AM          scripts
-a---- 9/9/2026   8:12 PM      118 .env
-a---- 9/9/2026   8:12 PM      118 .env.example
-a---- 9/20/2026 10:44 PM     2528 CHALLENGE_SUPPORT.md
-a---- 9/20/2026  4:02 PM     6994 README.md
-a---- 9/9/2026   8:12 PM      610 requirements.txt
```

## Step 2: Point to the existing Python environment

```powershell
$py = "C:\Master Programs - CMU\AIM_2026\94879-trackb-starter-kit\venv\Scripts\python.exe"
& $py --version     # Python 3.12.16
```

This reuses the team venv, which has the same `requirements.txt`, so no reinstall was needed.

## Step 3: Start the stack

```powershell
docker compose -f docker/compose.yaml up -d --build
docker compose -f docker/compose.yaml ps
curl.exe -i http://localhost:8000/health
```

```
NAME     IMAGE                         STATUS
broker   apache/kafka:latest           Up 16 seconds (healthy)
mlflow   ghcr.io/mlflow/mlflow:v2.14.1 Up 17 seconds (healthy)
scorer   docker-scorer                 Up 9 seconds (healthy)

HTTP/1.1 200 OK
{"model_loaded":false,"status":"ok"}
```

**Observation:** the B2 blind spot shows up before any fault is applied. No model has been trained yet, but the scorer is `healthy` and `/health` returns 200. The original healthcheck cannot tell "running" from "able to score".

## Step 4: Build the model (baseline pipeline)

**4a. Replay the sample ticks into Kafka** at 20 messages/second (782 messages, about 40 s):

```powershell
& $py scripts/replay.py --rate 20
```

![Step 4a: replay](evidence/b2/screenshots/s04a_replay.png)

The `Coordinator load in progress: retrying` warning is transient: Kafka had just started. All 782 messages were sent.

**4b. Compute features:**

```powershell
& $py features/featurizer.py --max_messages 400
```

![Step 4b: featurizer](evidence/b2/screenshots/s04b_featurizer.png)

400 feature rows were produced, flushed to parquet every 25 rows. That per-flush rewrite is the B1 bottleneck candidate.

**4c. Train:**

```powershell
& $py models/train_baseline.py
```

```
[train] baseline PR-AUC: 0.1978
[train] logistic regression PR-AUC: 0.2549
[train] saved scoring artifact to models/artifacts\model.pkl
```

The `pkg_resources` and Git warnings are harmless. Without Git, MLflow just can't record a commit SHA.

**4d. Rebuild the scorer (README step 5):**

```powershell
docker compose -f docker/compose.yaml up -d --build scorer
```

![Step 4d: scorer not recreated](evidence/b2/screenshots/s04d_rebuild_scorer_not_recreated.png)

**Observation:** the output says `Container scorer Running`, not "Recreated". The image layers are all `CACHED` (no code change), and the model is **mounted** from `models/artifacts`, not baked into the image. With no image or config change, Compose kept the old container, which had started before `model.pkl` existed. So the model was still not loaded.

## Step 5: Confirm the healthy baseline (spec B2 step 1)

```powershell
curl.exe -i http://localhost:8000/health                       # still model_loaded:false
docker compose -f docker/compose.yaml restart scorer
'{"midprice_returns":0.001,"spread_normalized":0.0002,"order_book_imbalance":0.1,"trade_intensity":12}' | Set-Content -Encoding ascii score_body.json
curl.exe -i http://localhost:8000/health
curl.exe -i -X POST http://localhost:8000/score -H "Content-Type: application/json" --data "@score_body.json"
```

![Step 5: baseline](evidence/b2/screenshots/s05_baseline_restart_health_score.png)

| | Before restart | After restart |
|---|---|---|
| `/health` | 200 `model_loaded:false` | 200 `model_loaded:true` |
| `/score` | — | **200** `{"score":6.514147292084231e-09,"spike":false}` |

The restart worked here because the config was correct and the model file now existed (a *transient* problem). `/health` returned 200 in **both** states, so it cannot distinguish them. The baseline score is identical to the team's Nov 27 run, which shows the pipeline is reproducible.

*(This step was captured as a screenshot only, not as a `.txt` evidence file.)*

## Step 6: Apply the B2 fault and reproduce the symptom (spec B2 step 2)

```powershell
mkdir evidence\b2
docker compose -f docker/compose.yaml -f docker/compose.b2-broken.yaml up -d --build scorer | Tee-Object evidence\b2\02_apply_fault.txt
```

![Step 6: apply fault (1)](evidence/b2/screenshots/s06_apply_fault_build_1.png)
![Step 6: apply fault (2)](evidence/b2/screenshots/s06_apply_fault_build_2.png)

`Container scorer Started` means a new container was created this time, because the config (`MODEL_PATH`) changed. The image is still entirely `CACHED`. The code is identical, so this is a **pure configuration fault**.

```powershell
docker compose -f docker/compose.yaml ps | Tee-Object evidence\b2\02_symptom.txt
curl.exe -i http://localhost:8000/health | Tee-Object -Append evidence\b2\02_symptom.txt
curl.exe -i -X POST http://localhost:8000/score -H "Content-Type: application/json" --data "@score_body.json" | Tee-Object -Append evidence\b2\02_symptom.txt
```

![Step 6: symptom](evidence/b2/screenshots/s06_symptom.png)

| Signal | Result |
|---|---|
| `docker compose ps` | scorer **`Up 5 minutes (healthy)`** |
| `GET /health` | **200** `{"model_loaded":false,"status":"ok"}` |
| `POST /score` | **503** `{"error":"model not loaded"}` |

**Green but broken:** the container had been "healthy" for 5 minutes while unable to score a single request.

## Step 7: Investigate before changing anything (spec B2 step 3)

All output was appended to `evidence/b2/03_investigation.txt`.

### Q1. What did the service log at startup?

```powershell
docker compose -f docker/compose.yaml -f docker/compose.b2-broken.yaml logs scorer | Tee-Object evidence\b2\03_investigation.txt
```

![Q1 logs (1)](evidence/b2/screenshots/s07_q1_logs_1.png)
![Q1 logs (2)](evidence/b2/screenshots/s07_q1_logs_2.png)

- First line: `WARNING: no model found at /app/models/artifacts/model-b2-missing.pkl ... Starting anyway`. The service looked for the wrong file name and **failed open**.
- `127.0.0.1 ... GET /health 200` every 10 s is Docker's healthcheck running inside the container. About 50 probes all passed.
- `172.18.0.1` lines are requests from the host (our `curl.exe`): `GET /health 200` at 12:19:20, then **`POST /score 503`** at 12:19:37.
- The healthcheck never calls `/score`, so it cannot notice the failure.

### Q2. What configuration is Docker actually using?

```powershell
docker compose -f docker/compose.yaml -f docker/compose.b2-broken.yaml config scorer | Tee-Object -Append evidence\b2\03_investigation.txt
```

![Q2 effective config](evidence/b2/screenshots/s07_q2_effective_config.png)

- `MODEL_PATH: /app/models/artifacts/model-b2-missing.pkl`. This is the merged result: the second `-f` file overrides `model.pkl` from `compose.yaml`. **This is the fault.**
- Volume `...\94879-trackb-b2-practice\models\artifacts` → `/app/models/artifacts` (read-only). The folder is correct.
- Scorer healthcheck: `urlopen('http://localhost:8000/health')`, interval 10 s, timeout 5 s, retries 5, start_period 10 s. **This is the blind spot.** The settings are fine, but the URL can never fail.
- (The `broker` section is included only because the scorer `depends_on` it. Its healthcheck, `kafka-broker-api-versions.sh`, is a real functional probe, which is a useful contrast.)

### Q3. What does the running container see?

```powershell
docker exec scorer printenv MODEL_PATH | Tee-Object -Append evidence\b2\03_investigation.txt
docker exec scorer ls -l /app/models/artifacts | Tee-Object -Append evidence\b2\03_investigation.txt
```

![Q3 inside container](evidence/b2/screenshots/s07_q3_inside_container.png)

```
/app/models/artifacts/model-b2-missing.pkl
-rwxrwxrwx 1 root root 1343 Dec  2 11:53 model.pkl
```

This rules out the alternative explanations: the model exists, it is readable (1,343 B), and the mount works. **Only the file name the program was given is wrong.** The timestamp 11:53 UTC matches training at 06:53 local time.

### Q4. What does the healthcheck test, and what has it returned?

```powershell
docker inspect scorer --format "{{json .Config.Healthcheck.Test}}" | Tee-Object -Append evidence\b2\03_investigation.txt
docker inspect scorer --format "{{range .State.Health.Log}}{{.Start}} exit={{.ExitCode}}{{println}}{{end}}" | Tee-Object -Append evidence\b2\03_investigation.txt
```

![Q4 healthcheck probes](evidence/b2/screenshots/s07_q4_healthcheck_probes.png)

All of the last 5 probes returned `exit=0` (pass).

### Diagnosis

- **Root cause:** a deployment configuration fault. `compose.b2-broken.yaml` sets `MODEL_PATH` to a nonexistent file. The model, mount, image and code are fine. The service catches the missing file, logs a warning and keeps serving without a model, so `/score` returns 503.
- **Why green:** the healthcheck calls `/health`, which always returns 200. It tests liveness ("Flask answers"), not readiness ("can produce a score").
- **Hypothesis:** scoring fails *only* because of `MODEL_PATH`. Correcting it alone will restore `/score` 200.
- **Falsified if:** `/score` still fails after the correction, or the log shows a different error.

## Step 8: Would a restart fix it?

```powershell
docker compose -f docker/compose.yaml -f docker/compose.b2-broken.yaml restart scorer | Tee-Object evidence\b2\04_restart_test.txt
curl.exe -s -i -X POST http://localhost:8000/score -H "Content-Type: application/json" --data "@score_body.json" | Tee-Object -Append evidence\b2\04_restart_test.txt
```

![Step 8: restart test](evidence/b2/screenshots/s08_restart_test.png)

**Still 503.** A restart reruns the same container with the same environment, so it reproduces the fault. Compare this with Step 5, where a restart *did* help because the problem was transient (the file didn't exist yet). A configuration fault doesn't go away on its own, so an automatic "restart when unhealthy" policy would loop forever.

## Step 9: Repair by changing configuration only (spec B2 step 5)

```powershell
docker compose -f docker/compose.yaml up -d --force-recreate scorer | Tee-Object evidence\b2\05_repair_config_only.txt
docker exec scorer printenv MODEL_PATH | Tee-Object -Append evidence\b2\05_repair_config_only.txt
curl.exe -s -i http://localhost:8000/health | Tee-Object -Append evidence\b2\05_repair_config_only.txt
curl.exe -s -i -X POST http://localhost:8000/score -H "Content-Type: application/json" --data "@score_body.json" | Tee-Object -Append evidence\b2\05_repair_config_only.txt
```

![Step 9: repair](evidence/b2/screenshots/s09_repair_config_only.png)

| | Broken | Repaired (original code) |
|---|---|---|
| `MODEL_PATH` | `model-b2-missing.pkl` | **`model.pkl`** |
| `/health` | 200 `model_loaded:false` | 200 `model_loaded:true` |
| `/score` | 503 | **200** `6.514147292084231e-09` |

**The hypothesis survives.** With no code, image or model change, scoring is restored, and the score is identical to the baseline. `--force-recreate` is needed because a container's environment is fixed when the container is created. `/health` was 200 in both states, so detection has not improved yet.

## Step 10: Design the hardening

| Option | Approach | Verdict |
|---|---|---|
| A | Make `/health` return 503 when there's no model | Rejected: mixes liveness and readiness. Restarting on liveness failure would loop on a config fault. |
| B | Exit at startup if the model is missing | Rejected: crash loop, no running service to diagnose |
| **C** | **Keep `/health` (liveness), add `/ready` (readiness) and point the healthcheck at it** | **Chosen:** separates "alive" (restart decisions) from "able to score" (traffic decisions) |

## Step 11: Code changes (spec B2 step 6)

**`scoring/score_service.py`:** block added between `load_model()` and `health()`:

```python
# [Begin - B2 change] Fixed, known-valid input used as a test ("canary") prediction.
_CANARY = {"midprice_returns": 0.0, "spread_normalized": 0.0001,
           "order_book_imbalance": 0.0, "trade_intensity": 10}


@app.route("/ready", methods=["GET"])
def ready():
    """[B2 change] Readiness: 200 only if this instance can actually score."""
    if _state["model"] is None:
        return jsonify({"ready": False, "reason": f"model not loaded from {MODEL_PATH}"}), 503
    try:
        x = pd.DataFrame([_CANARY])[FEATURE_COLUMNS]
        prob = float(_state["model"].predict_proba(_state["scaler"].transform(x))[0, 1])
        if not 0.0 <= prob <= 1.0:
            raise ValueError(f"canary probability out of range: {prob}")
    except Exception as exc:  # any failure in the scoring path means not ready
        return jsonify({"ready": False, "reason": f"canary score failed: {exc}"}), 503
    return jsonify({"ready": True, "model_path": MODEL_PATH, "canary_score": prob})
# [End - B2 change]
```

- `model is None` → 503 with the reason (catches B2 directly).
- The canary runs the **same** `transform → predict_proba` path as `/score`, so a model that loads but can't predict is also caught.
- `0 ≤ prob ≤ 1` checks that the output really is a probability.

**`docker/compose.yaml`:** scorer healthcheck:

```yaml
    healthcheck:
      # [B2 change] was /health (liveness only, always 200)
      test: ["CMD-SHELL", "python -c \"import urllib.request; urllib.request.urlopen('http://localhost:8000/ready')\""]
```

`urlopen` raises on HTTP 503, so the probe fails whenever the scorer cannot score.

**Lesson from the edit itself:** the first attempt pasted only `_CANARY`, without the `ready()` function, while `compose.yaml` already pointed to `/ready`. If that had been deployed, `/ready` would have returned 404 and the scorer would have been **permanently unhealthy even with a working model**. That is the "too strict" failure mode, and it is why Steps 12 *and* 13 are both required. The fix was checked with `python -m py_compile` before rebuilding.

## Step 12: Validate the improved detection, hardened code with broken config (spec B2 step 7a)

```powershell
docker compose -f docker/compose.yaml -f docker/compose.b2-broken.yaml up -d --build scorer | Tee-Object evidence\b2\06_hardened_with_broken_config.txt
```

![Step 12: build (1)](evidence/b2/screenshots/s12_hardened_build_1.png)
![Step 12: build (2)](evidence/b2/screenshots/s12_hardened_build_2.png)

`COPY scoring ./scoring` → **`DONE`** (not `CACHED`), which proves the new code went into the image. `--build` is required whenever code changes.

```powershell
docker inspect scorer --format "{{.State.Health.Status}} FailingStreak={{.State.Health.FailingStreak}}" | Tee-Object -Append evidence\b2\06_hardened_with_broken_config.txt   # run 3 times
```

![Step 12: health status](evidence/b2/screenshots/s12_health_status.png)

```
starting FailingStreak=1
unhealthy FailingStreak=6
unhealthy FailingStreak=14
```

The container goes `unhealthy` once the streak reaches `retries: 5` and stays unhealthy, because the fault does not heal itself. (The snapshot times were not recorded. In theory, unhealthy is reached about 50–60 s after start: 10 s start period plus 5 × 10 s.)

```powershell
curl.exe -s -i http://localhost:8000/health | Tee-Object -Append evidence\b2\06_hardened_with_broken_config.txt
curl.exe -s -i http://localhost:8000/ready  | Tee-Object -Append evidence\b2\06_hardened_with_broken_config.txt
curl.exe -s -i -X POST http://localhost:8000/score -H "Content-Type: application/json" --data "@score_body.json" | Tee-Object -Append evidence\b2\06_hardened_with_broken_config.txt
```

![Step 12: endpoints](evidence/b2/screenshots/s12_endpoints.png)

| Endpoint | Result | Meaning |
|---|---|---|
| `/health` | 200 `model_loaded:false` | Liveness unchanged (intentional: the process is alive) |
| `/ready` | **503** `{"ready":false,"reason":"model not loaded from /app/models/artifacts/model-b2-missing.pkl"}` | Readiness correctly fails and names the cause |
| `/score` | 503 | Not repaired. Only *detection* changed. |

**Same fault as Step 6, but now it shows red instead of a false green.**

## Step 13: Validate restored scoring, hardened code with fixed config (spec B2 step 7b)

```powershell
docker compose -f docker/compose.yaml up -d --force-recreate scorer | Tee-Object evidence\b2\07_hardened_with_fixed_config.txt
docker inspect scorer --format "{{.State.Health.Status}} FailingStreak={{.State.Health.FailingStreak}}" | Tee-Object -Append evidence\b2\07_hardened_with_fixed_config.txt
curl.exe -s -i http://localhost:8000/health | Tee-Object -Append evidence\b2\07_hardened_with_fixed_config.txt
curl.exe -s -i http://localhost:8000/ready  | Tee-Object -Append evidence\b2\07_hardened_with_fixed_config.txt
curl.exe -s -i -X POST http://localhost:8000/score -H "Content-Type: application/json" --data "@score_body.json" | Tee-Object -Append evidence\b2\07_hardened_with_fixed_config.txt
```

![Step 13: recreate](evidence/b2/screenshots/s13_recreate_fixed_config.png)
![Step 13: endpoints](evidence/b2/screenshots/s13_endpoints.png)

| Check | Result |
|---|---|
| Docker | `healthy FailingStreak=0` |
| `/health` | 200 `model_loaded:true` |
| `/ready` | **200** `{"canary_score":2.11493161557814e-05,"model_path":"/app/models/artifacts/model.pkl","ready":true}` |
| `/score` | **200** `{"score":6.514147292084231e-09,"spike":false}`, identical to the baseline |

The new check is **not over-strict**: a working service passes. No `--build` was needed because only the config changed. The canary score and the `/score` result match the team's independent Nov 27 run exactly.

---

## Housekeeping notes

- **Evidence encoding.** Windows PowerShell 5.1's `Tee-Object` writes UTF-16, which GitHub shows as binary. All `evidence/b2/*.txt` files were converted to UTF-8 (no BOM) with:
  ```powershell
  Get-ChildItem evidence\b2\*.txt | ForEach-Object { $t = Get-Content $_.FullName -Raw; [IO.File]::WriteAllText($_.FullName, $t, (New-Object Text.UTF8Encoding $false)) }
  ```
- **Returning to the team stack:** run `docker compose -f docker/compose.yaml down` here, then `docker compose -f docker/compose.yaml up -d --build` in the team folder. `--build` is needed because both folders build an image with the same tag, `docker-scorer`.
- **Not captured as `.txt`:** Steps 3–5 (baseline). They are documented by the screenshots and pasted output above.
