---
name: "Prompt Pilot"
genre: "prompt-design"
url: "https://github.com/PromptPilotCpt/Prompt_Pilot"
repo: "PromptPilotCpt/Prompt_Pilot"
license: "unknown"
stars: 3
language: "Python"
created: "2026-12-29"
updated: "2026-12-29"
forks: 0
open_issues: 0
commits_30d: 26
commit_cadence: "daily"
commits_90d: 26
size_kb: 279
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる48種類・2200超のプリセット、PNGへの設定保存と復元は、添付READMEでは確認できない。README記載の機能・手順を独立に実行検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/CY160909/status/2138763126229422084"]
fetched_at: "2027-01-01T00:43:22.014241+00:00"
---

# Prompt Pilot

## 出来ること

- アイデアにスタイル、構図、被写体、環境、照明の選択を加えて拡張プロンプトを作成し、選択内容の要約も出力する。対応する選択肢では「random」を指定できる。

## 目的・背景

- プロンプトの各要素を設定可能な選択肢として扱い、ComfyUIワークフローで利用できる拡張プロンプトを作るカスタムノード。

## 依存関係

- 追加のPythonパッケージは不要。ComfyUIにインストール済みのテキストエンコーダーを使用し、ノードで選択する。

## 実行条件

- ComfyUIのcustom_nodesにリポジトリを配置してComfyUIを再起動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIのインストール先で`cd ComfyUI/custom_nodes`、続けて`git clone https://github.com/PromptPilotCpt/Prompt_Pilot.git`を実行して再起動する。ノードの`MOSS/prompt`カテゴリからPrompt Pilotを追加し、アイデア、テキストエンコーダー、各選択肢を設定する。`enhanced_prompt`または`selections_used`の文字列出力をワークフローへ接続する。

## 変更履歴

- 2027-01-01: 初回登録
