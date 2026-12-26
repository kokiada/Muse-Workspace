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
