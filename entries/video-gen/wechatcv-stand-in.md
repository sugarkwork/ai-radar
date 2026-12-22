---
name: "Stand-In"
genre: "video-gen"
url: "https://github.com/WeChatCV/Stand-In"
repo: "WeChatCV/Stand-In"
license: "Apache-2.0"
stars: 796
language: "Python"
created: "2025-08-12"
updated: "2026-08-10"
forks: 51
open_issues: 28
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 11049
archived: false
flags: ["unverified"]
risk_notes: "READMEはWan2.1-14B-T2V向けv1.0とWan2.2対応版に触れている一方、記載されたQuick Startのモデル取得・推論手順は版ごとの要件が異なる可能性がある。実機での動作や生成品質は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135000332401025262"]
fetched_at: "2026-12-22T00:50:50.835165+00:00"
---

# Stand-In

## 出来ること

- 公式READMEは、参照画像の人物・被写体のidentityを保つ動画生成フレームワークとしてStand-Inを説明している。標準推論ではテキストプロンプトと参照画像を入力して動画を生成する例がある。作者は、LoRAとの併用やpose-controlled video generation、video stylization、face swappingなどへの統合も可能と述べている。

## 目的・背景

- 既存の動画生成モデルにidentity controlを追加し、被写体の一貫性を保つ動画生成を目指すとREADMEに記載されている。高いFace SimilarityとNaturalness、ベースモデルの1%の追加パラメータで学習したという性能説明は作者の主張で、独立実測ではない。

## 依存関係

- READMEの手順はPython 3.11のConda環境を作成し、requirements.txtをインストールする。Wan2.1-T2V-14B、antelopev2、Stand-Inのモデル重みを取得する手順が示されている。Flash Attentionは任意で、GPUとCUDAの互換性が必要とされる。

## 実行条件

- READMEはPython 3.11とCondaを使うセットアップ手順を示し、Flash Attentionを使う場合は対応するGPU・CUDAが必要としている。Wan2.1向けの標準推論ではinfer.pyにプロンプト、参照画像、出力先を指定する。Wan2.2向けにはdownload_models.py --wan_version 2.2と推論時の--wan_version 2.2、--fps 16、--base_pathの指定例がある。実行環境での動作は未確認。

対応言語: READMEはプロンプト入力に中国語と英語を明示的に対応すると記載。（出典: https://github.com/WeChatCV/Stand-In）
日本語対応: プロンプト入力は中国語と英語に対応すると明記されているが、日本語対応についてはREADMEに記載がないため不明。（出典: https://github.com/WeChatCV/Stand-In）

## 最短手順

- 公式READMEのQuick Startに従い、リポジトリをcloneし、Python 3.11のConda環境を作成してrequirements.txtをインストールする。次にpython download_models.pyでモデルを取得し、python infer.py --prompt "..." --ip_image "test/input/lecun.jpg" --output "test/output/lecun.mp4"を実行する。Wan2.2の場合はモデル取得に--wan_version 2.2を加え、推論にもWan2.2用の引数を指定する。

## 変更履歴

- 2026-12-22: 初回登録
