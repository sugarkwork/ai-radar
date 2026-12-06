---
name: "ComfyUI-Tripo"
genre: "3d-motion"
url: "https://github.com/Tripo-Developer/ComfyUI-Tripo"
repo: "Tripo-Developer/ComfyUI-Tripo"
license: "MIT"
stars: 372
language: "Python"
created: "2024-04-16"
updated: "2026-11-30"
forks: 44
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 7
size_kb: 13627
archived: false
flags: ["unverified"]
risk_notes: "Tripo APIの料金、利用上限、APIキー取得に必要なアカウントや支払い条件は、添付READMEでは確認できません。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/BeyondTheBoxCN/status/2129146258573140098"]
fetched_at: "2026-12-06T06:44:18.594064+00:00"
---

# ComfyUI-Tripo

## 出来ること

- 公式READMEによると、テキストまたは画像からの3Dモデル生成、URLからのモデル取り込み、メッシュ分割・補完、Smart low poly、Smart UV、アニメーション、形式変換、リトポロジーに対応します。Smart UVの入力はequivalent trianglesで80,000以下が必要で、READMEは「Generate model → Smart low poly → Smart UV → Preview 3D / Preview Image」の接続例を示しています。RefineとStylizeはTripo側でサポートされなくなり、ノードは保存済みワークフローから読み込めても実行できません。

## 目的・背景

- ComfyUIの画面内でTripoを使い、テキストや画像から3Dモデルを生成し、関連するモデル処理を行う拡張機能です。

## 依存関係

- READMEによると、ComfyUI拡張として導入し、`tripo3d>=1.0.0,<2.0.0`が必要です。バージョン2.0.0はTripo API v3を使用します。READMEではTripo API v2は2026-10-31に停止し、拡張1.xと`tripo3d` 0.xはその時点で動作を停止すると説明しています。

## 実行条件

- ComfyUI環境が必要です。利用にはTripoでAPIキーを生成し、環境変数`TRIPO_API_KEY`、ノード入力欄、または`config.json`のいずれかに設定する手順がREADMEに記載されています。READMEはAPIキー取得に必要なアカウントや料金、利用上限を説明していません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのソース導入手順は、リポジトリを`ComfyUI/custom_nodes/`に配置し、ComfyUIが使うPython環境で`pip install -r requirements.txt`を実行する方法です。その後、Tripo APIキーを環境変数`TRIPO_API_KEY`、ノード入力欄、または`config.json`に設定します。ComfyUI-Manager経由の検索・インストール手順も記載されています。

## 変更履歴

- 2026-12-06: 初回登録
