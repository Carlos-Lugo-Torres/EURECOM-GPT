# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->1035<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->166.7<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->65241.2<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
Terraform created again what I had built by hand in Phases 4 and 5: the Cloud Run service, its service account and roles, the custom BigQuery role and the tfidf table, loaded from the Parquet file. It also added things I never had: the alert, the error metric and the log sink. It did not create the bucket, the Firestore database or the chat:v2 image. It only reads the bucket, and the other two are not in the code. After the destroy those three are still there, and the APIs stay enabled. I think it is the right split, because the service comes back with one apply, but the trained model and the conversations do not.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
The first apply gave an error I did not expect: "Permission 'artifactregistry.repositories.downloadArtifacts' denied" when it was creating Cloud Run. It came together with the 403 about the IAM roles, so at first they looked like the same problem. Reading both messages I saw that this one was about the image repository: whoever deploys the service must also be able to read the image, and agent-operator could not. I gave it artifactregistry.reader only on that repository and the second apply created the 5 resources that were missing.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
I used 10 clients for 300 seconds, not the 20 clients for 120 seconds of the task sheet. With 20 it failed twice (29% and 43% errors): 3 instances with 5 requests each are only 15 places, and one /chat takes 11 seconds or more. With 10 clients I got 0.8% errors and 3 instances. The setting that made it scale was max_instance_request_concurrency = 5: ten requests do not fit in one instance, and Cloud Run adds new ones before the others are full. It stopped at 3 because of max_instance_count. With the default of 80, the ten requests would fit in one instance, so it would probably scale less and all the chats would share one CPU. The p99 (65 s) comes from /chat, which had a median of 36 s, while /health had 0.13 s.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT REGEXP_EXTRACT(httpRequest.requestUrl, r'run\.app(/[a-z]+)') AS path,
  COUNT(*) AS n,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(50)], 3) AS p50_s,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)], 3) AS p99_s
FROM `eurecomgpt-512908.eurecomgpt_logs.run_googleapis_com_requests`
WHERE httpRequest.status = 200
GROUP BY path
ORDER BY p99_s DESC
```

Result (path,n,p50_s,p99_s):

`/chat,149,63.005,261.413`
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
The Cloud Run service fails first, and I already saw it with only 20 clients. One /chat takes 11 seconds or more of CPU and there are at most 3 instances with 5 places each, so the rest wait and get a 429. I would see it in request_count by response code, and in the instance count stuck at 3. My alert would not always warn me, because it only looks at 5xx and my second load test had 187 errors 429 and no 5xx, so I would add 429 to it. The first change would be to make the model faster, because it calculates the whole context again for every character. Only after that I would raise max_instance_count, because with 11 seconds per chat I would be paying for a lot of slow instances. BigQuery and Firestore would come later.
<!--/answer-->
