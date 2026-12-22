---
name: "PyGPT"
genre: "agent-framework"
url: "https://github.com/szczyglis-dev/py-gpt"
repo: "szczyglis-dev/py-gpt"
license: "unknown"
stars: 2068
language: "Python"
created: "2023-04-09"
updated: "2026-10-06"
forks: 359
open_issues: 72
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 118016
archived: false
flags: ["unverified"]
risk_notes: "投稿文が示すGPT-6.3 Astraでの具体的なビルド実例は、添付READMEから確認できない。ライセンスはGitHub API上で不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2134193182690676803"]
fetched_at: "2026-12-22T12:30:42.266948+00:00"
---

# PyGPT

## 出来ること

- 公式READMEはPyGPTをLinux・Windows・macOS向けのデスクトップAIアシスタントと説明し、チャット、Agents、RAG、画像・動画生成、音声入出力、MCP、ファイル処理などの機能を列挙している。対応モデルや利用できる機能はプロバイダー、モデル、設定に依存する。

## 目的・背景

- デスクトップアプリから複数のクラウド・ローカルモデルやツールを利用するためのオープンソースAIアシスタントとしてREADMEに紹介されている。

## 依存関係

- ソース実行手順ではPython 3.10以上3.14未満とrequirements.txtを使用する。クラウドプロバイダーは利用者自身のAPI認証情報を使い、Ollama経由のローカルモデルは外部APIキー不要とREADMEに記載されている。

## 実行条件

- README記載のソース実行条件はPython >=3.10, <3.14。ビルド済み配布物はWindows 10/11向けMSI、Linux向け64-bitパッケージ（GLIBC >=2.35）などが案内されている。macOSはPyPIまたはソースからの導入が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから実行する場合、公式READMEの手順は次のとおり: `git clone https://github.com/szczyglis-dev/py-gpt.git`、`cd py-gpt`、`python3 -m venv venv`、仮想環境を有効化、`pip install -r requirements.txt`、`python3 run.py`。PyPIからは `pip install pygpt-net` の後に `pygpt`。

## 変更履歴

- 2026-12-22: 初回登録
