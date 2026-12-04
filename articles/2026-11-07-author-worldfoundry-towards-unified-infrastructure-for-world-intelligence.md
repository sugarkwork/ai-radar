---
name: "WorldFoundry: Towards Unified Infrastructure for World Intelligence"
genre: "article"
url: "https://arxiv.org/abs/2611.10771"
published: "2026-11-07"
flags: ["unverified"]
risk_notes: "論文の抽象部は再現可能な比較や「測定可能な世界知能」への前進を主張しているが、それらの有効性を独立に検証したものではない。リポジトリの推論にはLinux・NVIDIA CUDA GPU等が推奨・要求され、モデルごとにチェックポイント、依存環境、VRAM等の条件が異なる。"
type: "article"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ai_hakase_/status/2120352320353443903"]
fetched_at: "2026-12-01T05:40:36.706336+00:00"
---

# WorldFoundry: Towards Unified Infrastructure for World Intelligence

## テーマ

- WorldFoundryは、動画生成、3D/4D、embodied action、interactive worldのモデルを扱う推論・評価インフラ。論文は、持続的な状態表現を保ち、行動や介入に応じて更新し、時間的に整合した軌跡を生成するシステムを生成世界モデルと定義する。

## 著者の主張

- 著者らは、モデル・ベンチマークの発見、ランタイムとアセットの準備、実行オーケストレーション、成果物管理、可視化を統合し、モダリティ固有の入出力や評価手順を保ちながら比較できる基盤を提示したと述べる。論文によればカタログには270モデル、74ベンチマーク、62のメトリック項目があり、実行準備状況と評価上の証拠を分けて記録する。

## 裏取り・注意点

- arXiv論文の抄録で確認できるのは、基盤の設計・機能と著者らの主張であり、比較の再現性や評価の有効性を独立に実測した結果ではない。公式GitHub READMEにはカタログ閲覧やCLI、Python API、ブラウザStudio、ベンチマーク評価の手順がある。READMEの標準環境はLinuxとNVIDIA CUDA対応GPUを想定し、必要なGPU・チェックポイント等はモデルごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文: https://arxiv.org/abs/2611.10771
公式リポジトリと利用手順: https://github.com/OpenEnvision/WorldFoundry

## 変更履歴

- 2026-12-04: 初回登録
