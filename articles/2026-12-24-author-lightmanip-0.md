---
name: "LightManip-0：異なるロボットへの操作能力の転移"
genre: "article"
url: "https://tpsreport.news/news/lightmanip-0-cross-embodiment-robot-manipulation-model"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "記事の成功率や比較結果は企業報告に基づく。独立した再現性・実用性は未確認（unverified）。API料金、重みの配布条件、具体的な対応機種は確認できない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2136057564416647228"]
fetched_at: "2026-12-25T01:02:36.598669+00:00"
---

# LightManip-0：異なるロボットへの操作能力の転移

## テーマ

- LightManip-0の言語指示・画像・動作トークンを統合する構成と、異なる双腕ロボットへのゼロショット転移を紹介する技術ニュース。

## 著者の主張

- TPSは、連続的な動作軌道を離散トークンに変換し、計画と低レベル制御を一つの自己回帰モデルで扱う構成を説明する。記事によると、3種の双腕ロボットのデジタルツインで6作業を評価し、平均成功率43.8%を得たと開発元が報告している。場面に即した詳細な計画を与える実験では、RoboTwin 2.0の7作業で57.4%から75.1%に改善したという。

## 裏取り・注意点

- Light Originsの公式プレスリリースは、指示とカメラ映像をAPIに送り、計画に基づき視覚フィードバックで動作を調整する構成と、公開ベータ開始を説明している。新規ハードウェアにはインターフェース設定、低レベル制御の統合、校正が必要と明記されている。記事の数値は企業報告で、独立評価は確認できない。実機での成功率への一般化には注意が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- TPS記事（2026-12-24 08:06 UTC）：https://tpsreport.news/news/lightmanip-0-cross-embodiment-robot-manipulation-model
Light Origins公式発表（PR Newswire配信）：https://www.prnewswire.com/news-releases/light-origins-unveils-lightmanip-0-a-general-purpose-foundation-model-for-zero-shot-manipulation-across-robots-environments-and-tasks-302974753.html

## 変更履歴

- 2026-12-25: 初回登録
