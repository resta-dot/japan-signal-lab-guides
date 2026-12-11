# 法人番号で取引先の社名・所在地変更、登記記録の閉鎖を確認する方法

[English guide](monitor-japanese-suppliers.md)

購買・経理・取引先管理で使っているExcelやCSVから、**13桁の法人番号の列**を用意します。国税庁の法人番号公表サイトの日次差分と照合し、名称・所在地の変更、合併や登記記録の閉鎖など、取引先台帳の見直しにつながる公表情報を確認できます。

- **確認結果を記録する**。法人番号、公表日、差分ファイル番号、対応状況を記録できる[無料のExcel台帳](https://github.com/resta-dot/japan-signal-lab-guides/releases/tag/supplier-review-kit-2026-12-06)をダウンロードできます。
- **出力を先に確認する**。 [監査用CSVのサンプル](../samples/supplier-check-2026-09-20.csv)はアカウントや実行なしで閲覧できます。2026年8月25日公表ファイルを使った過去の確認例です。
- **自社の取引先をまず10社だけ調べる**。[最初の実行手順](#excelの法人番号でまず10社を確認する)で直近30日分を確認します。1 GBでの実行料の目安は**変更0件で$0.007、変更3件で$0.037**です。
- **法人番号の用意がまだなら**、[入力済みの1件デモ](https://apify.com/japan_signal_lab/japan-signal-lab/examples/check-japanese-supplier-changes-one-company-demo)で見本を確認できます。掲載ページの閲覧は無料で、実行料の目安は**$0.0152**です。

## Excelの法人番号でまず10社を確認する

1. [Apifyの商品ページ](https://apify.com/japan_signal_lab/japan-signal-lab?utm_source=github&utm_medium=guide_ja&utm_campaign=supplier_first_check_20261212)で **Use Actor** または **Try for free** を選びます。開発画面が表示された場合は **Source → Input** で入力フォームを開きます。
2. ExcelやCSVから確認済みの13桁の法人番号を10社分コピーします。番号は文字列として扱い、見出しや社名は含めません。見本の `LATEST_NTA_SAMPLE` を置き換え、既存API用の詳細リストは空欄にします。
3. **Customize for your own list** で **30日**を選び、終了日は空欄のままにします。**Run options → Maximum cost per run** を確認してから **Start** を選びます。10社で試す場合の上限設定例は **$0.05** です。上限により一部のファイルが未確認になる場合は、CSVとJSONの取得状況を確認します。 [Apifyの上限設定](https://docs.apify.com/actors/store#pay-per-event)
4. **Dataset** で変更内容と公式出典を確認し、**Company-by-company check report (CSV)** を取引先台帳の法人番号列と突き合わせます。対象ファイルと取得状況の記録には、併せてJSONレポートを保存します。

| CSVの表示 | 台帳での扱い |
| --- | --- |
| `MATCHES_EMITTED` | 変更レコードの適用日・公表日・ファイル番号を確認し、台帳更新の担当者に回します。 |
| `NO_MATCHES_IN_SELECTED_FILES` | 確認したファイル内の該当変更は0件です。現在の取引先の状態は別途確認してください。 |
| `UNCONFIRMED` / `NOT_MONITORED` | 取得状況や料金上限を確認し、対象を再確認します。 |

## 定期確認までの費用

| 利用例 | 変更0件 | 変更5件 |
| --- | ---: | ---: |
| 100社を1回確認 | $0.025 | $0.075 |
| 1,000社を1回確認 | $0.205 | $0.255 |

開始イベント1件で、$0.005 + 処理した法人番号数 × $0.00020 + 出力した変更件数 × $0.01 の試算です。開始イベント数はメモリ設定に応じます。30日を選んでも、実行1回につき各法人番号の照合料金は1件分です。CSVとJSONの確認レポートに追加のイベント料金はありません。 [Apifyの料金表](https://apify.com/japan_signal_lab/japan-signal-lab/pricing)

初回の結果が業務に合えば、監査期間を**1日**へ変え、法人番号リストと設定をApify Taskに保存します。次に、[Apifyのスケジュール](https://docs.apify.com/actors/running/schedules)から確認したい頻度でそのTaskを実行できます。例えば1,000社を月22回確認すると、変更分を除いて **$4.51/月**です。休業日などで公表ファイルが更新されない場合は、同じ公表日が含まれることがあります。公表日とファイル番号を見て判断し、実行を数日休んだ場合は**7日**で取りこぼしを確認します。

n8nを使っている場合は、[取引先レビュー用ワークフロー](supplier-review-n8n.md)を取り込めます。保存済みの確認結果から「変更あり」と「再確認が必要」を分けます。公開サンプルで試す場合は、ApifyアカウントやActor実行は不要です。

出典は[国税庁 法人番号公表サイトの日次差分](https://www.houjin-bangou.nta.go.jp/download/sabun/index.html)です。照合の範囲はレポートに含まれる公表ファイルに限られます。取引判断や現在の法的状態の証明には、目的に応じた別途確認が必要です。
