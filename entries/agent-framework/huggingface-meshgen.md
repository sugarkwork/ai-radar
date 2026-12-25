---
name: "MeshGen"
genre: "agent-framework"
url: "https://github.com/huggingface/meshgen"
flags: ["unverified"]
risk_notes: "READMEには対応OSの完全な一覧、Blenderの対応バージョン、各バックエンドの依存パッケージ一覧は記載されていない。Hyper3Dの無料利用条件はREADMEの記述のみで、上限や有効期間は不明。"
repo: "huggingface/meshgen"
stars: 959
forks: 86
open_issues: 25
size_kb: 16066
language: "Python"
created: "2024-10-14"
updated: "2026-10-22"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136061832561398100"]
fetched_at: "2026-12-25T01:20:25.984239+00:00"
---

# MeshGen

## 出来ること

- Blender内で自然言語の指示をエージェントに渡せる。READMEによると、llama.cpp、Ollama、Hugging Face、Anthropic、OpenAIをバックエンドとして選択できる。LLaMA-Meshによるローカルのメッシュ理解・生成と、Hyper3Dによるメッシュ生成を任意で有効化できる。

## 目的・背景

- Blenderの編集中にエージェントへ作業を指示するためのアドオン。READMEはAIを制作補助として位置付けている。

## 依存関係

- 選択したバックエンドに応じて、llama.cppを利用するローカル版、Ollamaサーバー、または各社のAPIを使用する。LLaMA-Meshはローカルで読み込み、Hyper3DにはAPIキーを設定する。

## 実行条件

- Blenderが必要。READMEではBlender内のローカル推論とLLaMA-Meshの利用に、VRAM 8GB以上のNVIDIA GPUとCUDA版アドオンを指定している。LLaMA-Mesh利用時はリモートAPIバックエンドを選ぶ。外部API利用時は各サービスのアカウントとキーを設定する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub Releasesから対象プラットフォーム用ZIPを取得する。
2. Blenderの Edit → Preferences → Add-ons → Install from Disk でZIPを選ぶ。
3. MeshGenの設定でLocalまたはRemoteを選び、モデルや接続先、必要なAPIキーを設定する。
4. 3DビューでNキーを押し、MeshGenタブを開く。
5. 指示を入力してSubmitを押す。

## 変更履歴

- 2026-12-25: 初回登録
