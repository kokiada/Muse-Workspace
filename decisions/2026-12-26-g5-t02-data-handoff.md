# G5-T02 ハンドオフ（Data & Infra）

## 結論

**ティック時刻変換の門は、現時点では未通過です。** 公式仕様だけでは変換規則を一意に決められません。cycle5の判定を始める前に、実際に使うHistData XAUUSDファイルとMetaQuotes-Demo実測で、以下の合否条件を通してください。固定EST前提では進めないでください。

## 1. 確定した仕様〔公式〕

### HistData

- XAU/USDのTick DataはGeneric ASCII形式で提供され、ダウンロード一覧では2009年3月開始と表示されます。
  - https://www.histdata.com/download-free-forex-historical-data/?/ascii/tick-data-quotes/XAUUSD
- Askが含まれるのはGeneric ASCIIのTick dataだけです。M1等のバー価格はBid基準です。実Bid/Askとスプレッドを使うなら、使うファイルがGeneric ASCII Tickであることをファイル名と中身で確認する必要があります。
  - https://www.histdata.com/f-a-q/ の “And, the spread information?”、“About the price data?”
- Tick行のフィールド順は `DateTime,Bid,Ask,Volume`、時刻形式は `YYYYMMDD HHMMSSNNN`（NNNはミリ秒）です。
  - https://www.histdata.com/f-a-q/data-files-detailed-specification/ の “2. Generic ASCII in Ticks”
- 公式の時刻基準は、FAQとファイル仕様の両方で「Eastern Standard Time (EST) time-zone WITHOUT Day Light Savings adjustments」とされています。
  - 同FAQの “What is the timeZone of the dates in the .csv files?”、同仕様のTick節末尾
- Volumeは意図的に除去されており、出来高としては使えません。各ファイルには、最大ギャップ、1分超のギャップ、平均ティック間隔を示すステータス情報が付きます。
  - 同FAQの “No volume information? Why?”、“Is the data reliable?”
- **由来は未確定です。** FAQ、ファイル仕様、ダウンロードページで確認した範囲では、上流のブローカー、銀行、集約フィード名は明示されていません。保証や認証もないと明記されています。したがって「HistDataの実スプレッド」は、MetaQuotes-Demoや実口座のスプレッドを代表するとは扱えません。
  - 同FAQの “Is the data reliable?”

### MetaTrader 5 / MetaQuotes-Demo

- Pythonの `copy_ticks_range(symbol, date_from, date_to, flags)` で指定範囲のティックを取得します。
  - https://www.mql5.com/en/docs/python_metatrader5
- MQL5の `CopyTicksRange` は範囲をミリ秒で指定し、`from_msc` 以上、`to_msc` 以下のティックを古い順に返します。
  - https://www.mql5.com/en/docs/series/copyticksrange
- フラグは、Bid/Ask変化が `COPY_TICKS_INFO`、Last/Volume変化が `COPY_TICKS_TRADE`、全ティックが `COPY_TICKS_ALL` です。変化しなかったフィールドには前ティックの値が入ります。
  - 同CopyTicksRangeのflags説明
- ティック構造は `time, bid, ask, last, volume, time_msc, flags, volume_real` です。`flags` でBid、Ask、Last、Volume、Buy、Sellのどれが変化したかを見ます。
  - https://www.mql5.com/en/docs/constants/structures/mqltick
- `TimeCurrent` は最後のクォートに基づくサーバー時刻、`TimeGMT` はPC設定から計算されるGMTです。サーバー時刻とUTCは別物として扱う必要があります。
  - https://www.mql5.com/en/docs/dateandtime

## 2. 公式仕様と観察報告の矛盾〔観察〕

以下は公式仕様ではなく、実ファイルを調べた第三者の観察報告です。確定扱いせず、検証すべき候補として使ってください。

- ある観察報告は、HistDataのTick/M1ファイルが公式説明と違い夏に1時間進むとし、2018年までは米国式、2019年以降は欧州式の切替日だったと報告しています。3月の欠けた1時間、10月の重複した1時間も報告されています。
  - https://autotradekit.com/guides/histdata-time-zone/
- 別の観察報告は、HistDataの行時刻をNew York現地時刻として扱い、米国DSTでUTCへ変換しています。また、2009年5月以前はBid/Ask列が逆だったと報告しています。
  - https://www.exactick.com/free-forex-tick-data
- MetaQuotes-Demoについては、冬UTC+2、夏UTC+3、欧州式DSTという観察報告がありますが、公式資料で恒久的なオフセットと切替日が保証されていることは確認できませんでした。
  - https://www.mql5.com/en/forum/515919

候補規則は少なくとも次の3つを並べて判定してください。

- A: 固定UTC-5（公式仕様どおり）
- B: America/New_York（冬UTC-5、夏UTC-4、米国式切替）
- C: 冬UTC-5、夏UTC-4、欧州式切替（3月最終日曜〜10月最終日曜）

12:00 ETに対応するファイル時刻は、Aでは冬12:00／夏11:00、Bでは通年12:00、Cでは通常12:00、米国と欧州の切替がずれる週だけ11:00です。16:00 ETも同じく1時間ずれます。

## 3. ティック時刻変換の合否条件

kiro-cliが実装し、ジェイクが再監査できる形で、事前登録に以下を固定してください。

1. **対象ファイルの固定**
   - 実際に使う全ファイルについて、ファイル名、対象年月、取得日、SHA-256、行数、先頭・末尾時刻、ステータス情報を記録する。
   - Generic ASCII Tickであること、列が `DateTime,Bid,Ask,Volume` であることを確認する。
   - 2009年3月〜5月を含む場合は、Bid/Ask逆転の観察報告があるため、その期間を除外するか、別途合否を分ける。

2. **年・時代ごとに分けて判定する**
   - 規則が時代で変わる可能性があるため、全期間を一括で判定しない。少なくとも年ごと、可能なら2018年以前／2019年以降を分ける。
   - 評価期間に3月・10月の米国／欧州切替ずれ週が含まれる場合、その週のマーカーがなければBとCを区別できないため、その週は未確定として不合格にするか、評価から除外する。
   - 切替ずれ週が評価期間に含まれない場合、BとCは含まれる日付では同じ変換になるため、その範囲に限って合格にできる。

3. **独立した時刻マーカーを2種類以上使う**
   - マクロ指標: CPI、雇用統計など08:30 ET発表、FOMC声明14:00 ET発表について、候補規則で変換した発表分と、その前後60分のティック数・値幅を比較する。発表日時は公式カレンダーで固定し、延期された発表は除外する。
     - 例: https://www.bls.gov/schedule/2026/home.htm
   - セッション境界: 週末前後の最後／最初のティック、日次休止に相当する長いギャップの開始・終了時刻が、季節でどう動くかを見る。ただしHistDataの上流フィードのセッション時刻自体が未確定なので、絶対時刻だけで決めず、マクロ指標と併用する。
   - 切替痕跡: 3月の欠けた1時間、10月の時刻の逆行と重複区間を探す。重複区間は、時刻だけでなくBid/Ask列まで一致するか確認する。

4. **合格条件**
   - 候補A/B/Cのうち1つが、独立マーカー2種類以上で一貫して支持されること。
   - 夏期間のマーカーでAとB/Cを区別できていること。切替ずれ週を含む場合は、その週のマーカーでBとCを区別できていること。
   - 説明できない時刻逆行、重複、欠落が残っていないこと。10月の重複を除く場合は、重複コピーを1つだけ除いた記録を残す。3月の欠落は復元できないため、欠落として記録する。
   - 変換は「ファイル時刻 → UTC → America/New_YorkのET」の順にし、ファイル時刻を直接ETとみなさないこと。変換規則IDと版を派生データに残すこと。

5. **不合格条件**
   - マーカーが候補間で割れる、夏期間または切替ずれ週のマーカーが不足する、対象ファイルが固定されていない、Bid/Ask列の向きが確認できない場合は不合格とし、cycle5判定へ進まない。

## 4. kiro-cliへ渡すMetaQuotes-Demo取得手順

実装コードは担当外なので、手順と確認項目だけ渡します。読み取り専用で、注文系関数は呼ばないでください。

1. Windows側MT5で、接続先サーバー名が `MetaQuotes-Demo` であること、対象シンボル名が想定どおりであることを記録する。口座番号や認証情報は共有記録に置かない。
2. 取得前に、PCのUTC時刻と、鮮度の高い最新ティックの `time_msc` をUTC表示した時刻を比べ、現在のサーバーオフセットを実測する。市場が閉じていて最新ティックが古い場合は、オフセット実測として使わない。
3. 過去範囲については、現在のオフセットをそのまま遡って適用しない。週末境界やマクロ指標などのマーカーで、対象期間のオフセットとDST切替を区間ごとに確認する。
4. 取得範囲は、まず「サーバー時計の表示時刻」として定義し、それを `copy_ticks_range` の入力にする。Pythonのnaive datetimeをPCローカル時刻として解釈させないよう、入力の作り方を固定して記録する。真のUTC範囲が欲しい場合は、実測オフセットでサーバー表示範囲へ変換してから取得する。
5. 原本取得は `COPY_TICKS_ALL` を使い、Bid/Ask変化だけの集計が必要な場合は `COPY_TICKS_INFO` との件数差も記録する。数値定数を直書きせず、シンボリック定数を使う。
6. 範囲は日または週単位に分割する。終端は含まれるため、保存側では半開区間として切り直し、隣接チャンクで同じティックを二重保存しない。
7. 初回取得で同期が終わっていない可能性があるため、同じ範囲を再取得し、件数とハッシュが安定するまでを同期確認とする。`None`、空配列、エラーコードを区別して記録する。
8. 保存は原本を不変に保つ形式にする。推奨はParquet＋JSONマニフェストで、列は `time, bid, ask, last, volume, time_msc, flags, volume_real` をそのまま保持する。UTC/ET変換列は派生として分け、変換規則IDを付ける。
9. マニフェストには、サーバー名、シンボル名、取得日時UTC、要求範囲、フラグ、端末／Pythonパッケージの版、行数、先頭・末尾 `time_msc`、SHA-256、再取得回数、エラー、実測オフセットとその根拠を入れる。大きい生データは共有リポジトリに置かない。

## 5. 欠損・重複の確認方法

### HistData

- 時刻が単調非減少か、逆行箇所はどこか。
- 同一ミリ秒の複数行は正常な別ティックであり得るため、時刻だけで重複削除しない。完全一致行、10月の重複区間、ファイル境界の重なりを分けて数える。
- `ask < bid`、`ask == bid`、価格が0以下、極端なスプレッド、Volumeが0でない行を数える。
- 60秒超ギャップを、週末、祝日、日次休止、切替時の欠落、それ以外に分類する。付属ステータス情報のギャップ報告と突き合わせる。
- ミリ秒が `000` の行の割合を記録し、時刻分解能が月によって変わっていないか見る。

### MetaQuotes-Demo

- `time_msc` が単調非減少か、`time` が `time_msc` の秒部分と一致するか。
- 同一 `time_msc` の複数ティックと、完全一致する重複行を分けて数える。
- `bid/ask` が0以下、または `ask < bid` の行、flagsの分布を記録する。
- ギャップをセッション境界とそれ以外に分け、再取得で件数とハッシュが安定するか確認する。
- チャンク境界で二重保存がないか、半開区間化の前後で件数を突き合わせる。

## 6. 未確認の範囲 / Open Questions

1. cycle5の評価期間と、実際に使うHistDataファイル一覧、取得日、ハッシュは何ですか。Generic ASCII Tickであることは確認済みですか。
2. 評価期間に、2018年以前、2019年以降、3月・10月の切替ずれ週、2009年3月〜5月は含まれますか。
3. MetaQuotes-Demoの正確なシンボル名、取得可能なティック履歴の深さ、端末ビルド、Windows PCの時刻同期状態は何ですか。
4. 実ファイルの時刻マーカー判定はkiro-cliが実行し、ジェイクが再監査する分担でよいですか。合格に必要なマーカー件数と一致率のしきい値は、事前登録で固定してください。
5. HistDataの上流フィード名は公式資料で確認できませんでした。由来不明のまま使う前提でよいか、Orchestrator判断をください。

門が通るまでは、HistData時刻もMetaQuotes-Demo時刻も、変換規則を確定したものとして扱わないでください。
