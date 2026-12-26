# 調査記録

## 2026-12-26

- 一次情報4件を受け取り、行番号と引用が原文と合うことを確認した。置き場は `research/sources/` である。
- SECの資料は証券、CMEの資料は金先物が対象である。MT5のXAUUSDの根拠には使わず、対象が違う資料として分けた。
- 残高500ドル、損切り1.25ドル以内という条件そのものの一次情報は、英語と日本語で探したが無かった。
- コスト0.45ドルは実測ではなく前提値である。内訳はスプレッド0.35ドル、滑り片道0.05ドル×2、手数料0ドルである。
- 判定フィードをMetaQuotes-Demoに固定した。記録は `decisions/2026-12-26-judgment-feed.md` にある。
- cycle3はNO TRADE、候補0件で終わった。記録は `cycles/cycle-003.md` にある。
- cycle4では、設定を凍結し、MetaQuotes-Demoのスプレッド実測で同じ標本を再評価する。
- cycle4はNO TRADEで、PMフィキシング後の順張り系統を棄却した。実スプレッドはHistDataの値であり、MetaQuotes-Demoの実測は未実施である。記録は `cycles/cycle-004.md` にある。
- ゆいの一次情報4件を research/sources/05から08へ入れた。Kedge/Hawser、note鑑定、SHINCO費用集計、指標発表の論文である。

## ゆい担当分

# log — 検索と取得の記録（ゆい担当分、2026-12-26）

## 検索した範囲
- 日本語: ゴールド スキャルピング 損切り幅 スプレッド 実践記録 EA バックテスト／損切り 10pips 20pips
- 英語: XAUUSD scalping EA backtest spread slippage stop loss practitioner／実ティック条件での販売ページ
- 英語論文: bid-ask spread macroeconomic announcement widening／gold macroeconomic news intraday reaction／Fleming Remolona／Balduzzi Elton Green／Andersen et al.／Smales gold announcements

## 取得できたもの
- sources/01-kedge-hawser.md 〔本人・宣伝あり〕
- sources/02-note-kantei.md 〔観察・宣伝あり〕
- sources/03-shinco.md 〔観察・宣伝あり〕
- sources/04-papers-announcement.md 〔論文〕要旨まで

## 無かった／未取得
1. 損切り幅1.25ドル以下・コスト込み・保留期間の報告まである本人実践記録は、今回の検索範囲では見つからなかった。見つかった本人記録は損切りをスプレッドの8倍分以上に取る設計や、ATR基準でスプレッド比を見送る設計だった。
2. XAUUSD現物CFDそのものの発表前後スプレッド拡大を測った論文は、今回の検索範囲では見つからなかった。金先物・米国債・為替の論文で代替している。
3. Elder, Miao & Ramchander (2012) は参考文献経由で所在のみ確認。原文・要旨は未取得。
4. 論文の全文は出版社制限のため未取得。要旨の範囲で記録している。原文保存は要旨ページの抜き書きまで。
5. 販売ページ・note・集計記事は著作物なので全文保存はせず、行番号付きの短い抜き書きと所在URLを保存した。

## 止めどきの判定
論点1〜3のいずれにも〔本人〕〔観察〕〔論文〕のいずれかが付き、新規検索で同じ顔ぶれ（MQL5販売系列、鑑定所、SHINCO、Smales系論文）が繰り返し出るようになったため、この周回はここで止める。未取得分は上のとおり明記。
- 09_official_mql5_order_properties_execution.txt（公式、注文と約定の決まり）
- 10_official_mql5_execution_modes_named.txt（公式、注文が決まる方式の名前と説明）
