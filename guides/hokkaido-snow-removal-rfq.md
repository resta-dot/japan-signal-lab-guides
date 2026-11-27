# How to find Hokkaido snow removal RFQs

For snow-clearing contractors and equipment-rental teams able to serve Japanese sites, a useful procurement feed answers three questions: what service is requested, when is the quotation due, and where are the official requirements? A request for quotation (RFQ) is a request for prices, not an awarded contract.

The [Japan Public Procurement Signals Actor](https://apify.com/japan_signal_lab/japan-buying-intent-signals) can filter selected Forestry Agency notices for Hokkaido snow removal and snow-clearing equipment rental. Start with the [free 28 November RFQ JSON sample](../samples/buying-intent-2026-11-28.json) and [copyable snow-workflow input](../samples/inputs/procurement-snow-preview.json). No account or Actor execution is needed to inspect those files.

## Decide whether the source fits your business

This workflow covers selected Forestry Agency quotations discovered through the [official Japanese government procurement API](https://www.kkj.go.jp/s/). It is not a nationwide snow-removal tender database, a list of private buyers or a qualification check. The issuer's prefecture can differ from the actual work site. Read the Japanese source and confirm that your business can meet its requirements before preparing a quote.

The Japanese keyword `除雪` refers to snow clearing; `除排雪` also covers removing or hauling snow. These are literal title/subject filters, not translations of detailed specifications. A generic category such as `other` does not mean that a matching snow-service subject is irrelevant.

## Inspect four Hokkaido snow RFQs

The [free RFQ JSON sample](../samples/buying-intent-2026-11-28.json) contains four Hokkaido Forestry Agency notices that the snow preset matched in a local check on **28 November 2026 at 07:28:39 JST** (`2026-11-27T22:28:39.485Z`). Each had a future quotation deadline at retrieval. The JSON records the date, and section 4 of each official notice provides the submission hours and instructions.

| Issuing office | Quotation requested | Published (JST) | Quote deadline (JST) | Official notice |
| --- | --- | --- | --- | --- |
| Hidaka North Forestry Office | Snow clearing and hauling at and around the forestry office premises | 2026-11-12 | **2026-11-30 17:00** | [Official PDF](https://www.rinya.maff.go.jp/hokkaido/apply/publicsale/hidakahokubu/attach/pdf/261112_1-1.pdf) |
| East Daisetsu Branch, Tokachi West Forestry Office | Snow-clearing equipment rental for office premises, lots 1–3 | 2026-11-13 | **2026-12-01 17:00** | [Official PDF](https://www.rinya.maff.go.jp/hokkaido/apply/publicsale/higasidaisetu/attach/pdf/261113-1.pdf) |
| Rumoi North Forestry Office | Equipment rental for forest-road snow clearing in the Teshio and Enbetsu districts | 2026-11-16 | **2026-12-07 17:00** | [Official PDF](https://www.rinya.maff.go.jp/hokkaido/apply/publicsale/rumoihokubu/attach/pdf/261116-1.pdf) |
| Konsen East Forestry Office | Snow-clearing equipment rental at the Nakashibetsu district forest office premises | 2026-11-25 | **2026-12-10 17:00** | [Official PDF](https://www.rinya.maff.go.jp/hokkaido/apply/publicsale/konsentoubu/attach/pdf/261125-1.pdf) |

| JSON field | What to review |
| --- | --- |
| `expectedPurchase` and `sourceTitle` | The Japanese subject. Open the notice and specifications to confirm equipment, lots and requirements. |
| `deadline` and `deadlineEvidence` | The quote submission date and supporting text. Check the official notice for the closing time and how to submit. |
| `sourceUrl` | The issuing office's public notice, including eligibility and submission instructions. |
| `license`, `attribution` and `retrievedAt` | PDL-1.0, the processing attribution and the UTC retrieval timestamp. Keep these with an export. |

The East Daisetsu notice covers three lots in a single Dataset record. Use the Japanese notice and specifications to check each lot. The four `open` values describe the snapshot at retrieval. Check the official source for the current deadline and any corrections or cancellation before preparing a quote.

The [22 October RFQ sample](../samples/buying-intent-2026-10-22.json) is a historical snapshot. Its Rumoi South snow-equipment example closed on **6 November 2026**, and all three archived quotations are past their published deadlines.

## Try a focused live preview

1. Open the [Actor Input page](https://console.apify.com/actors/e5ioYzQlqwUbTBxLK/input), choose **JSON**, and paste the [snow-workflow input](../samples/inputs/procurement-snow-preview.json) below.
2. Check your available Apify credit and maximum run charge. The unchanged published price is **$0.005 per run + $0.01 per emitted notice**; this input's ten-notice maximum costs at most $0.105 in PPE charges. A zero-match run still costs $0.005, and each repeated preview is billable again.
3. Start the run, then open **Procurement notices (Dataset)**. Read the buyer, Japanese subject, response date and official link. Open **Source coverage and zero-result explanation** to distinguish no matching notice from a source failure or result cap.
4. Add useful results to your own review sheet. Assign a reviewer and a bid/no-bid decision only after checking the original's site, eligibility, specification, time and submission method. The Actor does not send a message or submit a quotation.

```json
{
  "sources": ["forestry-quotes"],
  "lookbackDays": 30,
  "maxResults": 10,
  "onlyChanges": false,
  "keywords": ["除排雪", "除雪"],
  "prefectures": ["北海道"]
}
```

The keywords are OR matches: either can retain a notice. All other conditions still apply, including the 30-day source-date window and exclusion of expired/cancelled or unknown-deadline notices. Current match counts can be zero; the Actor never fills a live preview with archived examples.

## Monitor only after a useful preview

If the feed fits your work, change `onlyChanges` to `true`, use a stable monitor name and keep the same filters. The first completed monitoring run emits current matches, and later runs suppress unchanged versions. Use `eventId` to upsert/deduplicate in your own spreadsheet or integration; interrupted delivery can repeat a version. A run with no new notice still has the start charge.

Saving a Task or setting a schedule is your choice. Reading this guide creates neither. See the [complete Japan RFI and RFQ workflow](find-japan-rfi-rfq-opportunities.md) for the other supported use cases and API defaults.

## Source and feedback

Japan Signal Lab operates the linked paid Actor and processes the excerpts. The issuing agencies do not endorse this guide. See the [source and reuse notes](../SOURCES.md) and retain each row's source/processing attribution. No officials' contact details, bidder lists, private customer data or PDFs are redistributed here.

If the fields do not support your review process, the optional [workflow feedback form](https://github.com/resta-dot/japan-signal-lab-guides/issues/new?template=workflow-feedback.yml) accepts a concrete job or missing-field question. Do not post credentials, customer records or personal contacts. No purchase, review or testimonial is required.
