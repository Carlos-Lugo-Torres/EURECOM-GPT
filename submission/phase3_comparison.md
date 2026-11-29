# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->30.0<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.041<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->4.1<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->6<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
The local run was by far the fastest at 0.041 s, then Spark at 4.1 s, and the cloud MapReduce was the slowest at 30.0 s. The fair comparison is local vs cloud, because they are exactly the same word count on the same 60 documents and both found 2221 words. Locally it is just Python counting in memory. In the cloud, almost all the time goes into overhead: calling the function 16 times, reading and writing lots of small files in Cloud Storage, and the workflow starting each task (plus the retries in my chaos run). Spark did a heavier job, TF-IDF with two reduceByKeys and a join, and still only needed 4.1 s on one machine. That tells me the cloud job is not slow because of the computation, it is slow because of all the coordination and network trips around it.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
Spark had 4 stages, so 3 shuffles: one for the reduceByKey in term_freq, one for the reduceByKey in doc_freq, and one for the join. In the chaos run I counted 6 retries, so 6 of the 16 tasks (around 37%) failed at least once, or 6 failed attempts out of 22 (around 27%). With --chaos 0.3 I would expect roughly 7, so this fits.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
All the steps that build the TF-IDF table are transformations: flatMap and reduceByKey in term_freq, map and reduceByKey in doc_freq, and then map, join and map again in build_tfidf_rdd (parallelize just creates the starting RDD). The only action is collect. When I ran build_tfidf_rdd it came back instantly, because Spark only wrote down the plan. Nothing actually ran until collect, which launched 4 stages and 12 tasks, took 4.1 s and returned 5975 rows.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
The output of the first reduceByKey sits right after the first shuffle, between stage 0 and stage 1. If the worker with one of those partitions died, Spark would not start over. It would just rerun the task for that one partition, using the shuffle files stage 0 already wrote (51.0 KB), and keep everything else. So the recovery starts at that first shuffle boundary.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows, the mr-wordcount workflow (workflow.yaml)<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->the mr-worker Cloud Run function (main.py), called once per map or reduce task<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Cloud Storage, my eurecomgpt-512908-eurecomgpt bucket with the input, shuffle and output folders of each job<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->the partition() function in mapreduce.py, which does crc32(word) % num_reducers<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
It is hidden in the map_phase parallel step itself. A parallel step only ends when every branch is done, so reduce_phase cannot start until the last map task has finished.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
Retrying is safe because a map task only reads its own split and always writes its shuffle files under the same names, replacing whatever was there. The chaos failure also happens before the task does anything. So running a task twice gives the exact same files. If run_map appended to the files instead, a task that had written part of its output before failing would write it again on the retry, those words would be counted twice, and the result would not match the local one anymore.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
In the Steps view of the execution I could see some call_map attempts marked as Failed, followed by a successful retry a few seconds later (one failed at 3:39:50 and worked at 3:39:57). In the mr-worker logs that run had 6 requests answered with 503 and 16 with 200. Even so, the job finished as SUCCEEDED in 30.0 s (27.1 s without chaos), and the result was still identical to the local one: 2221 words and matches_local true.
<!--/answer-->
