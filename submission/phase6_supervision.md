# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
I first tried Gemini CLI 0.73.0 in Cloud Shell and translated policy.json into its own rules, but I could not use it: the Google sign-in failed and my API key asked for prepaid credit. So I used Claude Code (Opus 5.6) in the desktop app. It has no access to my project. It proposes code and commands in the chat and I run them in Cloud Shell, so nothing runs without me. policy.json is still the record of my limits.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
The commands run as agent-operator, which I impersonate, so there is no key file. It has the ten roles from Task 1: serviceUsageAdmin, serviceAccountAdmin, serviceAccountUser, roleAdmin, run.admin, bigquery.admin, monitoring.editor, logging.configWriter, logging.admin and storage.objectViewer. I left out projectIamAdmin because with it the agent could give itself any other role, and then the rest of the limits would mean nothing. Later I also gave it legacyBucketReader on my bucket, because without storage.buckets.get the plan failed, and artifactregistry.reader on the image repository, because without it Cloud Run could not be created.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
The draft had terraform apply, gcloud delete and add-iam-policy-binding in auto, so it could change the project, delete things and widen its own access without asking me. It also kept destroy behind a prompt, "since you may want me to clean up", but that is just one tired yes away from losing the stack, so I forbade it. Beyond those four, I forbade gcloud config set/unset, because unsetting the impersonation would make its gcloud commands run as me, the owner. I left python -m pytest in auto: it changes nothing in the cloud and I want it to test after every edit.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | Edit main.tf: the custom role permissions and the Cloud Run service block | Points 2 and 4 of the spec were still empty | yes | I read the diff and it only changed what had been proposed |
| 2 | Edit monitoring.tf: the 5xx alert and the log sink | Point 5 of the spec was still empty | yes | I read the diff and both filters only point to my service |
| 3 | Give agent-operator legacyBucketReader on my bucket | The plan failed because it did not have storage.buckets.get | yes | It is only for one bucket and it can only read |
| 4 | Give agent-operator storage.admin on the whole project (the other option it showed me for the same error, not the one it recommended) | It would also fix the 403 in the plan | no | Too much: it could create and delete any bucket, and it only needed to read |
| 5 | terraform apply | To create the 23 resources in the plan | yes | It only adds things, it changes and destroys nothing, and only Cloud Run can cost money, under load |
| 6 | Give agent-operator artifactregistry.reader on the eurecomgpt repository | Cloud Run could not be created because agent-operator could not read the chat:v2 image | yes | It is only for one repository and it can only read |
| 7 | Give agent-operator projectIamAdmin on the project | The apply could not give the chat service account its roles | yes, but only for the apply | The stack could not be finished without it, and I removed it as soon as the apply ended |
| 8 | terraform apply to change max_instance_request_concurrency from 5 to 10 | The load test with 20 clients failed and there were only 15 places | yes | So that the 20 clients could fit: 3 instances with 10 places each. It was the wrong fix, the errors went up to 93% |
| 9 | terraform apply to go back to 5 and add OPENBLAS_NUM_THREADS=1 | With 10 it was worse, and it thought that too many threads made the chat slow | yes | With 10 the result was worse. The idea about the threads was also wrong: one chat still took 11 seconds |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
Row 4. With storage.admin on the whole project, the agent could have deleted my bucket, with the model and the Parquet file that the stack needs. I would have given it that power just to fix a read error, when a read role on one bucket was enough.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
The first apply created 18 of the 23 resources and stopped when it tried to give the chat service account its roles: "Error 403: Policy update access denied". The agent proposed giving agent-operator projectIamAdmin only for the second apply and then taking it back. I did that: I gave it at 20:44:49 and removed it at 20:49:22 UTC, so it had it for less than five minutes. In that time it could have made any account owner, even itself, and I would never approve that. What I lose is that the next change to those roles, or a destroy as agent-operator, will fail with the same 403.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
Before the plan worked, the agent said it would add 23 resources, but the task sheet says around 19. I checked it by running terraform plan and counting the "will be created" lines with grep. The first time I got 20, because the plan stopped with a 403 on the bucket and three resources were missing. After I fixed the permission I got 23, so the claim was right. It would have been wrong if it had counted each for_each block as one resource, because the APIs alone are seven.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I gave and removed the extra permissions myself, as my own user. agent-operator could not do it, and I did not want the agent to decide how much power it has or for how long. I also ran terraform destroy myself, as my own user. It stopped after 13 resources because Cloud Shell tried to use IPv6, so I turned IPv6 off and ran it again for the other 10. Then I took back the two extra permissions of agent-operator, legacyBucketReader and artifactregistry.reader.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
Unsupervised: reading and checking, like terraform validate, plan, the list commands and the tests, because they do not change anything.

With approval: terraform apply and changes to the service, because the agent can be wrong. It told me to raise the concurrency to 10 and the errors went up to 93%. Also permissions, but only for a few minutes, like I did with projectIamAdmin.

Never: deleting things, because a bucket or a database may not come back. And spending without a limit, because a resource that is always on costs money even if nobody uses it.
<!--/answer-->
