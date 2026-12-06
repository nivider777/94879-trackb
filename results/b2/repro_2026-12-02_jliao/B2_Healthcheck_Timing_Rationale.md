# B2 Readiness Check: Timing Parameters and Rationale

*94-879 Track B, Team 3 · Prepared by Justin Jiahuei Liao*  
*This is for the final memo, in response to Prof. Steier's question at the final project presentation (how the health check interval and timing were decided).*  
The final memo for our B2 challenge analysis and walk through are available in the Github repo ([https\://github.com/nivider777/94879-trackb/tree/master/results/b2/repro\_2026-12-02\_jliao](https://github.com/nivider777/94879-trackb/tree/master/results/b2/repro_2026-12-02_jliao)) while this document is dedicately for /ready healthcheck timing parameter analysis.

## **1\. Memo-ready paragraph (for the B2 "Recommendation and tradeoffs" section)**

**Timing.** The scorer's healthcheck probes /ready with interval: 10s, timeout: 5s, retries: 5 and start\_period: 10s. These are the starter kit's values. We changed only the endpoint, so the before/after comparison isolates that change. We then checked that the values suit /ready. Docker runs the probe 10 s after start and again 10 s after each probe completes, for the container's whole life, not just at startup. The container is marked unhealthy after 5 consecutive failures and healthy again on the first success. Failures in the first 10 s do not count, which gives the model time to load. Our fault returns status code 503 in milliseconds, so detection takes about 50 s. Our run showed probes 10 s apart. If the scorer hangs instead, each probe waits the full 5 s timeout, which stretches detection to about 75 s. Five retries tolerate transient slowdowns (CPU, I/O or network spikes) of up to about 40 s without false alarms. A probe every 10 s costs about 0.1% of one CPU. Shorter settings would detect faster but alarm more often. For production we would use the same probe as a Kubernetes readinessProbe; removing an instance from traffic is cheap and reversible, so it could use a lower failure threshold than liveness.

## **2\. Configuration (docker/compose.yaml, scorer service)**

## ![B2 healthcheck timing](evidence/b2/screenshots/B2_Healthcheck_Timing_Rationale.png)

| Parameter | Value | What Docker does with it |
| :---- | :---- | :---- |
| test | urlopen('http\://localhost:8000/ready') | Runs a canary prediction through scaler.transform → predict\_proba. Any non-2xx response (503) or an exception means the probe failed. **\[B2 change\]**: previously /health, which always returned 200\. |
| interval | 10 s | First probe 10 s after the container starts, then 10 s after each previous probe *completes*. It runs continuously for the container's whole life. |
| timeout | 5 s | A probe that has not finished within 5 s is killed and counted as a failure. |
| retries | 5 | Status becomes **unhealthy** after 5 *consecutive* failures. One success resets the count and restores **healthy**. |
| start\_period | 10 s | Grace period for initialization: failures in it do not count toward the 5 retries. A success during it marks the container healthy immediately. |

All four timing values are the starter kit's original settings for the scorer (unchanged in 94879-trackb-starter-kit.zip). Our only change was the probe target, /health → /ready.

## **3\. How long detection takes**

| Failure mode | Probe timeline (seconds after start) | Unhealthy after |
| :---- | :---- | :---- |
| **Fast failure**: the service answers 503 immediately (our B2 fault: model not loaded) | Probes at ≈10, 20, 30, 40, 50\. Each fails within milliseconds. | **≈ 50 s** |
| **Hang**: the service accepts the connection but never answers (e.g., deadlock, overload) | Each probe waits the full 5 s timeout, so the cycle is 10 s wait \+ 5 s probe \= 15 s. Failures land at ≈15, 30, 45, 60, 75\. | **≈ 75 s** (the upper bound I quoted in class) |
| **Recovery**: the fault is fixed while the container keeps running | The next successful probe. | ≤ 10 s after the fix |

**Observed** (evidence/b2/06\_hardened\_with\_broken\_config.txt, Nov 27): FailingStreak \= 1 at t \= 15 s and 4 at t \= 45 s (status still "starting"), then status "unhealthy" with FailingStreak \= 7 at t \= 75 s. The last five probe timestamps are 10.06–10.08 s apart, each exiting 1\. That matches the fast-failure row: a probe every 10 s, with the fifth failure, and so unhealthy, at about 50 s. The Dec 2 reproduction on a second machine showed the same behaviour (FailingStreak 6, then 14). Before the change this fault was *never* detected: the container stayed "healthy" for the whole 5-minute observation.

## **4\. Why these values are appropriate for /ready**

| Parameter | Rationale | Evidence |
| :---- | :---- | :---- |
| **timeout 5 s** | The timeout should be far above normal response time, so a probe fails on time only when the service is genuinely stuck, not merely busy. | /ready latency over 5 calls: 4.4, 4.4, 4.8, 7.1, 11.2 ms (evidence/b2/07). 5 s is about 450× the worst observed call. |
| **interval 10 s** | Balances detection speed against probe cost. Each probe is one real prediction, so it should be cheap relative to the interval. | About 11 ms of work every 10 s is about 0.1% of one CPU. Halving the interval would halve detection time but double probe load and log noise. |
| **retries 5** | A single failed probe is weak evidence. In a real environment a probe can fail once because of a CPU spike, a garbage-collection pause, slow storage or a network glitch. Requiring 5 consecutive failures avoids marking a healthy service unhealthy and prevents status "flapping". | Tolerates a transient slowdown of up to about 40 s (4 failed probes) without an alarm. A persistent fault like ours fails every probe and is still caught in about 50 s. |
| **start\_period 10 s** | Gives the service time to load the model before failures count, so a normal startup is never reported as a fault. | The model is a 1,343-byte pickle (logistic regression, 4 features) and loads in well under a second, so 10 s is generous. A large model would need a longer grace period. |

## **5\. Alternatives considered (sensitivity)**

| Setting | Detection (fast failure) | Tolerated transient glitch | Assessment |
| :---- | :---- | :---- | :---- |
| interval 5 s, retries 3 | ≈ 15–20 s | ≈ 10 s | Faster, but one short slowdown can flip the status. More false alarms. |
| **interval 10 s, retries 5 (ours)** | **≈ 50 s** | **≈ 40 s** | **Balanced. Matches the kit's original values, so only the endpoint changed.** |
| Docker defaults (interval 30 s, timeout 30 s, retries 3\) | ≈ 90 s | ≈ 60 s | Slower detection, and a 30 s timeout would let a hung service go unnoticed far longer. |

The right point depends on cost: how expensive is a minute of failed scoring, compared with a false alarm that pages an operator or removes a healthy instance from traffic? For a spike-alert service, about 50 s of undetected outage is a large improvement over the original behaviour (never detected) while keeping false alarms rare.

## **6\. What the timing does not do, and production guidance**

* **Unhealthy is a signal, not an action.** Docker Compose marks the container unhealthy but neither restarts it nor stops traffic to it. We deliberately did not tie /ready to restarts: our restart test showed a configuration fault survives restarts, so automatic restarts would loop forever.  
* **Production mapping.** In Kubernetes, use /ready as a readinessProbe (e.g., periodSeconds 10, timeoutSeconds 5\) to take the instance out of traffic. Removing an instance from traffic is cheap and reversible, so this probe can use a lower failure threshold (e.g., 3\) for faster gating. Keep /health as the livenessProbe with a more tolerant threshold, because a liveness failure triggers a restart.  
* **Alerting.** Alert on the unhealthy transition, and add a pre-deploy check that MODEL\_PATH exists. That prevents this fault entirely, rather than detecting it about 50 s after deploy.  
* **Limits.** A passing probe shows the model *can* score, not that its scores are correct (B3). Timings come from one run on each of two machines; the 10 s cadence is the configured value, confirmed by the probe timestamps.