# Japan Signal Lab: supplier, alcohol-market and procurement research

Practical guides and small, dated samples for teams working with Japanese companies. Inspect the data before deciding whether an automated workflow is useful.

**For winter-service teams:** [Find Hokkaido snow-removal RFQs](guides/hokkaido-snow-removal-rfq.md), inspect a free example, then use a focused input for selected Forestry Agency quotations. Live previews are separately billable; the guide does not create a schedule or contact a buyer.

| Your job | Start here | Inspect without running an Actor |
| --- | --- | --- |
| Keep an existing Japanese supplier or CRM list up to date | [Monitor Japanese suppliers for closures and address changes](guides/monitor-japanese-suppliers.md) · [日本語で始める](guides/monitor-japanese-suppliers-ja.md) | [Free Japanese Excel review log](https://github.com/resta-dot/japan-signal-lab-guides/releases/tag/supplier-review-kit-2026-12-06) · [Example results CSV](samples/supplier-check-2026-09-20.csv) · [Coverage JSON](samples/supplier-check-2026-09-20.json) |
| Research potential Japanese alcohol wholesale or ecommerce partners | [Find alcohol wholesalers and ecommerce operators in Japan](guides/find-japan-alcohol-partners.md) | [Three-record partner-research CSV](samples/liquor-partner-research-2026-09-20.csv) |
| Check selected Japanese public-sector RFQs and RFIs for your services | [Three practical procurement workflows](guides/find-japan-rfi-rfq-opportunities.md#three-practical-workflows-with-copyable-inputs) | [Four-notice Hokkaido snow RFQ JSON sample](samples/buying-intent-2026-11-28.json) |

**These are dated examples, not live company-status certificates, confirmed purchases or customer results.** Each guide explains the dates, scope, source and limitations. Supplier and liquor samples were checked on 2026-09-20. The latest procurement sample was checked on **2026-11-28 JST** and covers Hokkaido snow clearing and equipment rental. Its status values reflect retrieval. The procurement guide includes copyable inputs for bathroom repairs, vehicle inspections and snow-equipment rental. The [22 October procurement excerpt](samples/buying-intent-2026-10-22.json) is archived and all three of its response deadlines have passed. Use GitHub's **Raw / Download raw file** control for a file. Import corporate numbers as **Text**, not numbers, in Excel or your CRM.

## Get a fresh result for your own workflow

- [Japan Supplier & KYB Change Monitor on Apify](https://apify.com/japan_signal_lab/japan-signal-lab): exact corporate-number watchlist monitoring, with a separate company-by-company check report.
- [Japan Liquor License Leads & Signals on Apify](https://apify.com/japan_signal_lab/japan-liquor-license-signals): official monthly liquor-license publications, with a small first-run preview.
- [Japan Public Procurement Signals — RFI & RFQ on Apify](https://apify.com/japan_signal_lab/japan-buying-intent-signals): selected Forestry Agency quotation notices and Osaka City RFIs, with a maximum 10-notice live preview.

Japan Signal Lab publishes these guides and operates the linked **paid** Actors. Static samples are free to inspect; running an Actor uses its published pay-per-event pricing and available Apify credits. No account is needed to read these guides. There is no email signup, contact enrichment or advertising tracker.

## Try the output without preparing your own input

- [Supplier live one-event demo — expected PPE $0.0152](https://console.apify.com/actors/0NQVu328uYLMIEeJ3/input): keep **LATEST_NTA_SAMPLE**, the one-day window and an empty end date. The Actor selects one real event from the newest retained NTA file; it is not a check of a company you monitor. For your own list, replace the sample text with your verified corporate numbers and choose the audit period.
- [Liquor historical demo — ten records, expected PPE $0.12](https://console.apify.com/actors/oADiu8kyT9Zo1PP7X/input): keep **Hokkaido / 10 results** and click **Start**. For current research, open **Customize** and clear the July 2026 month.

The Supplier rolling demo replaces the expired fixed-date example; its latest Owner QA was verified on 2026-10-28. The Liquor demo is historical and its source was rechecked on 2026-10-10. Neither is a live company-status certificate or buyer list. If you previously used an Actor, **Restore example input** replaces your saved form with the current schema example; existing API calls and saved tasks are not migrated.

The [procurement live preview](https://console.apify.com/actors/e5ioYzQlqwUbTBxLK/input) is different: keep **10 results** to inspect whatever currently qualifies in the selected sources. Published PPE is $0.005/run + $0.01/notice (10 costs $0.105). It can return fewer or no notices; check the source summary. The [free 28 November RFQ sample](samples/buying-intent-2026-11-28.json) provides a predictable format example without running anything. For a focused review, use the guide's [three input presets](guides/find-japan-rfi-rfq-opportunities.md#three-practical-workflows-with-copyable-inputs); these remain billable live previews, not free Actor runs.

**Is trying again free?** The static files above can be inspected repeatedly without running an Actor or creating an account. Each Actor run, including a repeated demo, uses the published PPE pricing again. Available Apify account credits may cover a run, but this is not an unlimited free trial. Check your available credit before starting; reopening a saved result does not rerun it.

## 日本語での用途

- **[取引先台帳の更新確認](guides/monitor-japanese-suppliers-ja.md)**：ExcelやCSVの法人番号で、国税庁の日次差分を照合します。直近30日を確認する手順、監査用CSVの見方、定期実行の費用を掲載しています。
- **酒類事業者の提携候補調査**：卸売・輸出入・通信販売の免許区分と変更内容を出典付きで確認します。新設企業一覧、購入意欲や提携希望の確認済みリストではありません。
- **公的調達案件の確認**：対象を林野庁の見積募集・大阪市のRFIに限定し、発注主体・調達対象・回答期限・公式出典を確認します。全国入札一覧や購入確定・受注保証ではありません。

## Questions or useful missing fields?

Use this repository's [workflow feedback form](https://github.com/resta-dot/japan-signal-lab-guides/issues/new?template=workflow-feedback.yml). Describe the job you are trying to do and which sample field is missing. Do not post API tokens, private watchlists, customer information or personal contact details. A public issue is optional; no review or testimonial is requested.

## Source and reuse

Samples contain selected corporate public records and official procurement-notice facts, not personal contact lists. They are processed by Japan Signal Lab, not endorsed or produced by the issuing agencies. See [source and reuse notes](SOURCES.md). Actor source repositories remain private; this repository contains only publication-ready guides and examples.
