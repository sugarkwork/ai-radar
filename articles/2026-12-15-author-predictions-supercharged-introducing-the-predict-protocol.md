---
name: "Predictions, Supercharged: Introducing the Predict Protocol"
genre: "finance-quant"
url: "https://predict.fun/news/predictions-supercharged-introducing-the-predict-protocol"
published: "2026-12-15"
flags: ["unverified"]
risk_notes: "取引速度、約定成功率、ガス消費、耐性、ghost fill対策などの効果はPredictによる説明であり、独立した実測・検証は確認していない。記事では独自Combo作成と早期cash outは「Soon」とされ、今回の提供状況はこの記事から確認できない。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/TC8880/status/2132887404826755560"]
fetched_at: "2026-12-26T07:47:11.089787+00:00"
---

# Predictions, Supercharged: Introducing the Predict Protocol

## テーマ

- Predict Protocolのアップグレード告知。2つ以上の市場を組み合わせ、すべての予測が正しい場合にのみ成立する複数レッグ予測「Combos」と、注文実行・決済・リスク管理に関する変更を紹介している。

## 著者の主張

- Predictは、注文とキャンセルのmatching engineへの経路を簡素化し、fill-or-kill注文の決済をよりガス効率化したと説明する。また、取引の信頼性やtakerの約定成功率の向上、複数のyield source対応、ghost fills等を軽減するための保護策を挙げている。これらは記事中のPredictによる説明である。開発者向けドキュメント、SDK、専用テスト市場を2026-12-17に公開予定と告知している。

## 裏取り・注意点

- 公式開発者ドキュメントでは、Predictの注文はoff-chainのorder bookで扱われ、取引はon-chainでsettleすると説明されている。API/SDKの連携先としてTypeScriptとPythonのSDK、REST API、WebSocket API、BNB MainnetおよびTestnetが記載され、MainnetはAPI keyが必要、Testnetは不要とされる。公式changelogは2026-12-17にPredict protocolのAPI追加を記録している。記事の約定・速度・ガス等の効果は公式の自己説明で、独立実測ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 公式記事: https://predict.fun/news/predictions-supercharged-introducing-the-predict-protocol
公式開発者ドキュメント: https://dev.predict.fun/introduction
公式changelog: https://dev.predict.fun/changelog

## 変更履歴

- 2026-12-26: 初回登録
