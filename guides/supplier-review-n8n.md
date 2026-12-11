# Review Japanese supplier registry changes in n8n

Use this workflow after an Apify check to prepare a purchasing or master-data review. It separates suppliers with published registry changes, suppliers that still need checking, and suppliers with no matching event in the files inspected.

## Try the archived report

1. [Download the n8n workflow](https://github.com/resta-dot/japan-signal-lab-guides/releases/download/supplier-review-n8n-2026-12-12/japan-supplier-change-review.n8n.json). In your existing n8n instance, select **Import from File** in the workflow menu.
2. Run **Start manual review** once. The workflow reads an [archived coverage report](../samples/supplier-check-2026-09-20.json) published with this guide. The test uses a public file and needs no Apify account or Actor run.
3. Open the output of **Separate changes and incomplete checks**. The sample has **one row in `reviewQueue`, zero in `recheckQueue`, and one `checkedWithoutMatch`**. The second corporate number in the archived sample is a format test. [n8n import documentation](https://docs.n8n.io/workflows/export-import/)

| Output | How to use it |
| --- | --- |
| `reviewQueue` | Review the matching Dataset event and official source before approving any change to the supplier record. `alsoCheckCoverage` indicates that additional matches may be unresolved. |
| `recheckQueue` | Follow up on suppliers with incomplete or missing coverage. Check the run summary for source failures or cost limits. |
| `checkedWithoutMatch` | Retain the original report and the checked date window. This count covers the files inspected. Verify current legal status separately if your process requires it. |

## Use your own report

1. [Check 10 suppliers with your own corporate numbers](monitor-japanese-suppliers.md#run-a-first-check-with-10-of-your-own-suppliers). When the run finishes, copy its **Run ID** from Apify Console.
2. In **Read saved supplier report**, replace the URL with `https://api.apify.com/v2/actor-runs/YOUR_RUN_ID/key-value-store/records/COVERAGE-REPORT`. Keep **GET**. Select **Generic Credential Type → Header Auth** and set `Authorization` to `Bearer YOUR_APIFY_TOKEN` in your private n8n credential. Keep your run information and token out of shared workflow files. [Apify record endpoint](https://docs.apify.com/api/v2/actor-run-key-value-store-record-get) · [Apify API authentication](https://docs.apify.com/api/v2#authentication)
3. Run the workflow and review the reported date window. The GET request retrieves a saved report. It does not start an Actor run.
4. Once the first check fits your process, save your settings as an [Apify task](https://docs.apify.com/actors/running/tasks) and [schedule it in Apify](https://docs.apify.com/actors/running/schedules) at the frequency you need. Scheduled Actor runs use the [published pricing](https://apify.com/japan_signal_lab/japan-signal-lab/pricing). For each review, set the exact Run ID of the report you intend to read. This keeps failed or missing reports visible and avoids reusing an older successful run by accident.

For 1,000 suppliers and 22 weekday runs, at one $0.005 start event per run and zero matching changes, estimated Actor charges are **$4.51 per month**. The per-run maximum set in Apify can limit how much coverage a run completes.

If a field or outcome is missing from this review, [tell us which step needs it](https://github.com/resta-dot/japan-signal-lab-guides/issues/new?template=workflow-feedback.yml). Describe the step without sharing private supplier information.
