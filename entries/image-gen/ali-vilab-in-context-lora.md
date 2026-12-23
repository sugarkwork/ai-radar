---
name: "In-Context LoRA"
genre: "image-gen"
url: "https://github.com/ali-vilab/In-Context-LoRA"
repo: "ali-vilab/In-Context-LoRA"
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報では不明。AI-Toolkitの依存パッケージの詳細はREADMEに未記載。学習時間は作者の見積もり。 GitHub APIでライセンスを確認できていません。"
stars: 2073
forks: 94
open_issues: 33
size_kb: 10176
language: "unknown"
created: "2024-11-01"
updated: "2024-12-20"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2135543159413178590"]
fetched_at: "2026-12-23T11:47:19.156188+00:00"
---

# In-Context LoRA

## 出来ること

- 条件画像と生成対象画像を一枚に連結し、自然言語でタスクを指定する。画像セット間の関係を学習させたり、別の画像セットを条件として生成したりできる。READMEによると、用途ごとの追加学習が必要。映画の絵コンテやビジュアルアイデンティティ設計向けの学習済みモデルも紹介されている。

## 目的・背景

- 作者は拡散Transformer向けに、画像間の関係をタスクに応じて学習する汎用的な枠組みとしてIC-LoRAを提案している。絵コンテ生成では複数シーンの構成を扱う。

## 依存関係

- 学習にはAI-Toolkitを利用する。READMEには設定ファイル config/movie-shots.yml とサンプルデータ data/movie-shots.zip が示されている。ComfyUI用の絵コンテ生成ワークフローも案内されている。

## 実行条件

- 作者によると、サンプル学習はメモリ24GB以上の単一GPUで実行できる。GPUメモリに応じて設定ファイルの resolution を調整する。OSとGPU以外の詳細な環境要件はREADMEに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. AI-Toolkitをセットアップし、必要な依存関係を導入する。
2. config/movie-shots.yml をAI-Toolkitの config/ に配置する。
3. data/movie-shots.zip をAI-Toolkitの data/movie-shots に展開する。
4. 必要に応じて resolution を調整する。
5. AI-Toolkitのディレクトリで `python run.py config/movie-shots.yml` を実行する。

## 変更履歴

- 2026-12-23: 初回登録
