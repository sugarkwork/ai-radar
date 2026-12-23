---
name: "Guaardvark"
genre: "agent-framework"
url: "https://github.com/guaardvark/guaardvark"
repo: "guaardvark/guaardvark"
stars: 429
forks: 78
open_issues: 21
size_kb: 244967
language: "Python"
created: "2026-03-11"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2122860345626677715"]
fetched_at: "2026-12-23T10:17:26.353879+00:00"
---

# Guaardvark

## 出来ること

- READMEによると、ローカルファイルとのチャット、RAG、デスクトップ・ブラウザーを使うエージェント、並列コーディングエージェント、動画・画像・音楽・音声生成を統合する。MCP経由で外部のコーディングエージェントと連携できる。デスクトップ・シェル・ブラウザーのツールは許可リストへの追加まで非公開と説明されている。

## 目的・背景

- 作者は、自分のハードウェアで複数のAIタスクを実行し、GPUの使用をオーケストレーターで調整するセルフホスト環境を目的としている。クラウドAPIキーや従量課金が不要という説明はREADMEの主張。

## 依存関係

- READMEでは言語モデルなどにOllama、生成処理にComfyUIおよび独自GPUサービスを利用すると説明している。AMD Linux向けにはROCmイメージが案内されている。各構成の詳細な依存バージョンは添付範囲では不明。

## 実行条件

- READMEはLinux＋NVIDIA、Windows 11＋WSL2、Docker、Apple Silicon macOSの導入経路を案内する。作者の対応表ではGPUなしでもチャット、文書RAG、音声入出力、Swarm、動画エディター、MCPが利用可能。16 GB NVIDIAでは一部の大型MiniMax H3を除く画像・動画モデルなどを対象としている。モデルごとの条件が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux＋NVIDIA向け手順では、必要なら `sudo apt install -y curl git` で準備する。`https://guaardvark.com/install.sh` の内容を確認してから `bash install.sh` で導入し、起動後に画面を開く。スクリプトはリポジトリを `~/guaardvark` に複製して `./start.sh` を実行すると説明されている。既存の起動済み環境とコーディングエージェントを連携する場合は、チェックアウト内で `guaardvark mcp install`、接続診断には `guaardvark mcp doctor` を使用する。

## 変更履歴

- 2026-12-23: 初回登録
