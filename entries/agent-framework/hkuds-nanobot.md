---
name: "nanobot"
genre: "agent-framework"
url: "https://github.com/HKUDS/nanobot"
repo: "HKUDS/nanobot"
license: "MIT"
stars: 51048
language: "Python"
created: "2026-02-01"
updated: "2026-12-28"
forks: 8861
open_issues: 630
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 163810
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Mr_Buzzoni/status/2137487722646302866"]
fetched_at: "2026-12-28T11:11:11.174667+00:00"
---

# nanobot

## 出来ること

- READMEによると、nanobotはAIモデルをブラウザー、ターミナル、チャットアプリから利用するセルフホスト型ワークスペース。WebUIでは会話を最大4つのペインに分け、会話中に後続メッセージをキューに入れたり、`@`でセッション間のコンテキストを参照したりできる。TUIと単発実行CLI、15以上のチャットアプリ連携、MCPプリセット、画像生成、メモリ、スケジュールタスクとトリガー、リモート接続などの機能・案内がREADMEに記載されている。

## 目的・背景

- READMEは、単一の軽量なPythonゲートウェイとWebUIを中心に、重いデスクトップランタイムを使わず複数の会話を扱える環境として紹介している。

## 依存関係

- READMEにはPython 3.11以上と、クラウドプロバイダー、OAuthサブスクリプション、またはローカルモデルサーバーのいずれかが必要と記載されている。

## 実行条件

- README記載の要件はPython 3.11以上。macOS/Linux、Windows向けインストーラーと、uv、仮想環境内のpip、ソースからの導入手順が掲載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語のドキュメントへのリンクはREADMEにある。モデル機能の日本語対応はREADMEでは確認できない。（出典: https://github.com/HKUDS/nanobot）

## 最短手順

- README記載の手順: `uv tool install nanobot-ai`（または仮想環境で`python -m pip install nanobot-ai`）を実行し、`nanobot webui`を起動する。WebUIのSettings → Modelsでモデルプリセットを追加し、ワークスペースフォルダーを選んでメッセージを送る。

## 変更履歴

- 2026-12-28: 初回登録
