# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
google_cloud_run_v2_service.chat, line 125 (min_instance_count = 1)
<!--/answer-->

<!--answer:fault_a_what-->
The spec says min 0 and that nothing may run while idle. With 1, one instance is on all day even if nobody uses the chat. That is about 720 hours a month, or 2.6 million GiB-seconds with 1 GiB, when the free tier is 360,000.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
google_project_iam_member.chat_roles, line 69 (roles/bigquery.dataViewer)
<!--/answer-->

<!--answer:fault_b_what-->
The spec asks for a custom role with only bigquery.tables.get and bigquery.tables.getData, in place of any broad viewer role. dataViewer on the project lets the chat read every dataset, also eurecomgpt_logs with the request logs. The service is public, so if someone broke into it they could read all of that.
<!--/answer-->

<!--answer:fault_b_fix-->
```hcl
resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "chattfBigQueryReader"
  title       = "Chat BigQuery Reader (Terraform)"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_roles" {
  for_each = toset([
    "roles/bigquery.jobUser",
    "roles/datastore.user",
  ])
  project = var.project
  role    = each.key
  member  = "serviceAccount:${google_service_account.chat.email}"
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
google_logging_project_sink.requests_to_bq, line 196 (no dataEditor binding for its writer identity, and unique_writer_identity is not set)
<!--/answer-->

<!--answer:fault_c_what-->
The sink has its own service account, but nobody gives it permission to write in the eurecomgpt_logs dataset. The apply works and the chat works, but the request logs never arrive in BigQuery. You only find out the day you need them, and by then those logs were never exported.
<!--/answer-->

<!--answer:fault_c_fix-->
```hcl
resource "google_logging_project_sink" "requests_to_bq" {
  name                   = "${var.service_name}-requests-to-bq"
  destination            = "bigquery.googleapis.com/projects/${var.project}/datasets/${google_bigquery_dataset.logs.dataset_id}"
  filter                 = "resource.type = \"cloud_run_revision\" AND resource.labels.service_name = \"${var.service_name}\" AND logName = \"projects/${var.project}/logs/run.googleapis.com%2Frequests\""
  unique_writer_identity = true
  bigquery_options {
    use_partitioned_tables = true
  }
}

resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
I would approve it after the three fixes and two small changes. The resources block needs cpu_idle = true, because the provider docs say that if you write resources without it, the CPU is not limited to requests any more. The sink_writer_identity output from the spec is also missing. The hardest fault to notice after apply is the sink, because everything else works normally. I would find it by sending some requests and checking with bq ls that the table exists, like I did in Task 6.
<!--/answer-->
