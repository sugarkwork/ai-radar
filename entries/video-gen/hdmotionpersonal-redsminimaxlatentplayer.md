---
name: "H3LatentPlayer"
genre: "video-gen"
url: "https://github.com/hdmotionpersonal/REDsMiniMaxLatentPlayer"
flags: ["unverified"]
risk_notes: "動作・再現性は未検証。TAEH3重みの入手先、対応OS、必要なComfyUIバージョンはREADMEでは不明。"
repo: "hdmotionpersonal/REDsMiniMaxLatentPlayer"
stars: 5
forks: 5
open_issues: 0
size_kb: 435
language: "Python"
created: "2026-12-03"
updated: "2026-12-05"
archived: false
license: "GPL-3.0"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/aiaicreate/status/2134474883484770521"]
fetched_at: "2026-12-21T11:07:38.394887+00:00"
---

# H3LatentPlayer

## 出来ること

- .h3latentを選択し、TAEH3でデコードしたJPEGフレームをComfyUIキャンバス上でプレビューする。グラフ実行やKJNodesは不要とREADMEに記載。再生、一時停止、停止、コマ送り、ループ、シークに対応。Latent、Video Only、Audio Onlyの各出力から保存済みテンソルを下流ノードへ渡せる。

## 目的・背景

- MiniMax H3のlatentをComfyUI上で確認し、ワークフローへ読み込むためのノード。READMEによるとフレーム単位のプレビューはlatentの各時刻に1枚で、標準時間グリッドでは17k+5のパターンから元の長さを推定する。フレームレート情報がない場合は24 fpsを仮定する。

## 依存関係

- ComfyUIとtaeh3.safetensorsが必要。デコーダーはComfyUI-KJNodes由来と記載。追加のPythonパッケージ要件はREADMEに記載なし。

## 実行条件

- 重みをComfyUI/models/vae_approxに配置する。アップロードしたlatentはComfyUI/input/h3latentplayerに保存され、ワークフローはlatent_fileに相対パスを保持する。音声のみのファイルは映像プレビューを表示しない。音声がない動画にはAdd empty audio to latentを使用できる。GPL v3。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/H3LatentPlayerにcloneする。
2. taeh3.safetensorsをComfyUI/models/vae_approxに配置する。
3. ComfyUIを再起動し、videoカテゴリからH3LatentPlayerを追加する。
4. Open .h3latentでファイルを選択する。下流で使う場合はLATENT出力を接続してワークフローを実行する。

## 変更履歴

- 2026-12-22: 初回登録
