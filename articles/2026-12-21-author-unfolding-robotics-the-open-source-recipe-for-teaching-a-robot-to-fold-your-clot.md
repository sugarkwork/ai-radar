---
name: "Unfolding Robotics: The Open-Source Recipe for Teaching a Robot to Fold Your Clothes"
genre: "article"
url: "https://huggingface.co/blog/lerobot/robot-folding"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "記事の手順は実用性・再現性を独立確認していない。成功率は記事著者による20回の実機試行（各レベル10回）の報告で、著者も試行数による統計的不確実性を記載している。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135325322879103480"]
fetched_at: "2026-12-23T01:38:50.962008+00:00"
---

# Unfolding Robotics: The Open-Source Recipe for Teaching a Robot to Fold Your Clothes

## テーマ

- LeRobotを使った両腕ロボットによるTシャツたたみの構築・学習レシピ。ハードウェア、データ収集、モデル学習、実機評価までを扱う。

## 著者の主張

- 記事著者は、8組の両腕OpenArm、3台のRGBカメラなどを使い、全データ5,688エピソードから選別・追加収集した1,200エピソードで微調整した実験2.5が、20回の評価で総成功率90%（平置き開始100%、丸めた状態開始80%）だったと報告。推奨手順として、タスク手順を先に定義し、品質と一貫性を重視して収集、SARMで採点し、ベースラインの失敗を映像で確認、RTCとアクション補間を有効にし、相対アクションで学習、必要に応じてDAggerで失敗箇所の修正データを集める流れを示す。RTC評価例と相対アクション統計の事前計算・学習コマンドも掲載されている。これらは記事著者の記述・実験報告であり、独立実測の結果ではない。

## 裏取り・注意点

- 記事本文に手順、コマンド例、実験条件と結果が記載されているため、記事そのものを出典とする。公開日は記事ページ上で2026-12-21と確認。成功率は各タスク10試行ずつの計20試行で、著者も試行数による不確実性を説明している。手順の実用性、再現性、記事中の実験結果は独立確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Hugging Face Blog: https://huggingface.co/blog/lerobot/robot-folding

## 変更履歴

- 2026-12-23: 初回登録
