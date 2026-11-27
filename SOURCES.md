# Sources and processing disclosure

Supplier and liquor source notes checked on 2026-09-20. Procurement source and reuse terms rechecked on 2026-11-28 JST. Reuse terms are set by the issuing source.

The [28 November procurement sample](samples/buying-intent-2026-11-28.json) was extracted from a bounded request to the official government procurement API at **07:28:39 JST** (`2026-11-27T22:28:39.485Z`). The search covered 30 calendar days, 30 October through 28 November, and returned 46 of 46 indexed rows. Applying the existing Forestry source and Hokkaido snow preset rules found four open RFQs. Each submission date and 17:00 JST cutoff was verified against section 4 of its public official PDF.

The [22 October](samples/buying-intent-2026-10-22.json) and [13 October](samples/buying-intent-2026-10-13.json) excerpts are archives. All of their response deadlines have passed. The original status values describe retrieval.

| Sample | Issuer and source | Reuse terms | Processing and limits |
| --- | --- | --- | --- |
| Supplier check | [National Tax Agency Corporate Number Publication Site](https://www.houjin-bangou.nta.go.jp/download/sabun/index.html), 2026-08-25 difference file 27873 | [Issuer terms](https://www.houjin-bangou.nta.go.jp/en/riyokiyaku/) referencing Public Data License 1.0 | Exact-number matching and per-number coverage report by Japan Signal Lab. One historical file, not a complete registry. |
| Liquor partner research | [NTA Sapporo July 2026 PDF](https://www.nta.go.jp/about/organization/sapporo/sake/menkyo/hambai/data/r08/07/pdf/sapporo.pdf), published 2026-08-31 | [NTA terms](https://www.nta.go.jp/chuijiko/copy.htm) referencing Public Data License 1.0 | Three corporate rows, English processing labels and a research instruction added by Japan Signal Lab. Street addresses and contacts omitted. |
| Procurement RFQ samples | Forestry Agency Hokkaido quotation notices discovered through the [official 官公需 API](https://www.kkj.go.jp/s/). Each row retains the original notice PDF URL. | [Hokkaido Regional Forest Office terms](https://www.rinya.maff.go.jp/hokkaido/use/link.html) and [MAFF terms](https://www.maff.go.jp/j/use/link.html) reference [Public Data License 1.0](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0). The [portal API terms](https://www.kkj.go.jp/s/?tc=1) apply to discovery. | Japan Signal Lab selected and normalized the notice facts. The sample includes Japanese subjects, short deadline evidence, processing attribution and the retrieval timestamp. Status is as of retrieval. |

Attribution: Created by Japan Signal Lab based on the linked National Tax Agency and Forestry Agency publications. The material has been selected and processed; it is not produced or endorsed by the issuing agencies. Retain each row's source links, license and processing disclosure when reusing samples. Third-party rights and any source-specific exceptions remain applicable. No logos, source images or personal contact lists are redistributed here.

Samples are dated examples. No customer activity, creditworthiness, buying intent or partnership interest is implied.

Procurement notices evidence an official request for a quotation or information, not a committed order, awarded budget or guaranteed contract. The Actor's separate Osaka RFI source requires explicit CC BY 4.0 notice HTML; no Osaka row is included in this RFQ excerpt. Issuer-specific exceptions and third-party rights remain applicable.
