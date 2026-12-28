---
name: "NVIDIA AI Blueprint: PDF to Podcast"
genre: "agent-framework"
url: "https://github.com/NVIDIA-AI-Blueprints/pdf-to-podcast"
repo: "NVIDIA-AI-Blueprints/pdf-to-podcast"
license: "Apache-2.0"
stars: 892
language: "Python"
created: "2024-12-12"
updated: "2026-10-14"
forks: 242
open_issues: 26
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 24796
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/RealMarvelX/status/2125111281015218606"]
fetched_at: "2026-12-27T23:51:20.062076+00:00"
---

# NVIDIA AI Blueprint: PDF to Podcast

## 出来ること

- PDFを主な情報源としてポッドキャスト用の台本を生成し、音声化するBlueprint。対象PDFに加えて複数の参照PDFとガイド用プロンプトを指定でき、既定では2人構成、`--monologue`を付けると1人構成の音声を生成する。

## 目的・背景

- NVIDIA NIMを使い、PDFの内容を音声コンテンツに変換するアプリケーションの構築例を示す。READMEは、プライベートネットワーク上で動かし機密データを共有せずに運用できる構成を説明している。これはREADMEに記載された用途・説明であり、独立した運用検証ではない。

## 依存関係

- README記載の構成要素は、NVIDIA NIMの応答生成、Doclingによる文書取り込み・抽出、ElevenLabsの音声合成、Redis、MinIO。Docker Composeでサービスを起動し、Python依存関係はUVで管理する。構成要素は用途やインフラに合わせて設定変更できるとREADMEにある。

## 実行条件

- Docker ComposeのクイックスタートはUbuntu 20.04または22.04、sudo権限、Docker Engine、Docker Compose 2.29.1以上、Gitを前提とする。既定のNVIDIA API Catalog NIMエンドポイントを使う場合は、GPUなしの環境でも実行可能とされ、8 CPUコア、RAM 64 GB、ディスク100 GB、パブリックIPが要件として記載されている。ローカルでNIMをホストする場合はNVIDIA AI Enterprise開発者ライセンスが必要。NVIDIAとElevenLabsのAPIキーも必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、Docker等を用意してNVIDIAとElevenLabsのAPIキーを取得し、リポジトリをclone、`.env`にキーと`MAX_CONCURRENT_REQUESTS=1`を設定、`make uv`で依存関係を導入、`make all-services`でサービスを起動する流れ。続いて`source .venv/bin/activate`を実行し、`python tests/test.py --target <pdf1.pdf> --context <pdf2.pdf>`で生成する。入力PDFは既定で`samples`ディレクトリにあるものとして扱われる。

## 変更履歴

- 2026-12-28: 初回登録
