---
name: "SparkDiffusion / SparkStreamer"
genre: "video-gen"
url: "https://github.com/AlibabaResearch/SparkDiffusion"
repo: "AlibabaResearch/SparkDiffusion"
license: "Apache-2.0"
stars: 169
language: "Python"
created: "2026-12-17"
updated: "2026-12-17"
forks: 32
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 19277
archived: false
flags: ["unverified"]
risk_notes: "速度向上値はREADMEに記載された作者側の主張で、独立実測ではない。SparkStreamerのH3アダプターとベースモデルはMiniMax H3 Community Licenseの条件が適用され、Apache-2.0ではない。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/Lann330/status/2133936889510187504"]
fetched_at: "2026-12-18T16:08:35.818449+00:00"
---

# SparkDiffusion / SparkStreamer

## 出来ること

- Wan 2.1/2.2の動画拡散モデル向けに、RoLa疎注意機構、CrossDistill少ステップ蒸留、独自演算子を組み合わせた推論高速化を提供する。T2V/I2Vのチェックポイントを公開。別系統のSparkStreamerはMiniMax-H3 33Bを基盤に、チャンク単位の音声付き動画生成を行う。README記載の速度値は作者の報告である。

## 目的・背景

- DiT動画生成の注意計算とサンプリングステップを減らし、推論を高速化することを目的としている。

## 依存関係

- README抜粋で確認できるのは、SparkDiffusion推論時の独自演算子は外部の疎注意リポジトリを必要としないこと。SparkStreamerの配布アダプター利用には別途MiniMax-H3ベースモデルが必要。その他の依存関係は提示されたREADME範囲では確認できない。

## 実行条件

- SparkStreamerはvLLM-Omniを使う配信経路がREADMEに記載されている。READMEは配布済みのpacked merged transformerで32GB GPU 1基から利用可能と説明するが、性能・実用性の独立確認はない。その他の実行条件は提示範囲では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは単一ケースのT2V/I2V推論ラッパーを`scripts/inference/`に配置していると案内している。具体的な実行コマンドは提示されたREADME範囲にないため、公式リポジトリの手順を参照。

## 変更履歴

- 2026-12-18: 初回登録
