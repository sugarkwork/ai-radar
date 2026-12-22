---
name: "MagenticLite"
genre: "agent-framework"
url: "https://github.com/microsoft/magentic-ui"
repo: "microsoft/magentic-ui"
license: "MIT"
stars: 10143
language: "Python"
created: "2025-05-05"
updated: "2026-12-17"
forks: 1020
open_issues: 27
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 53420
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134287893732462638"]
fetched_at: "2026-12-21T19:28:04.703947+00:00"
---

# MagenticLite

## 出来ること

- 公式READMEは、ブラウザーとローカルファイルシステムをまたぐワークフローとして、Web調査、フォーム入力、ファイル管理を説明しています。また、操作中に利用者が指示・承認・引き継ぎでき、重要な操作の前に確認を求めるとしています。これはREADMEに記載された機能説明で、独立した実機検証ではありません。

## 目的・背景

- Microsoft AI FrontiersによるMagentic-UIの次世代版として、少ない計算資源で動かすことを目指し、オーケストレーター用のMagenticBrainとブラウザー操作用のFaraを組み合わせるとREADMEに記載されています。ブラウザーセッションはQuicksandの軽量VMサンドボックス内で動作すると説明されています。

## 依存関係

- READMEのクイックスタートではuvとPython 3.12を使い、PyPIからmაგენტic_ui 0.2.0以上をインストールします。モデルエンドポイントを接続するため、利用可能なエンドポイントの準備が必要です。

## 実行条件

- READMEのクイックスタート対象はmacOSまたはWindows上のWSLです。仮想環境を有効化してパッケージをインストール後、mაგენტic-ui --port 8081を実行し、表示されたローカル画面のオンボーディングからモデルエンドポイントを接続します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `mkdir magentic-lite && cd magentic-lite`、`uv venv --python=3.12 --seed .venv`、`source .venv/bin/activate`、`uv pip install "mაგენტic_ui>=0.2.0"`、`mაგენტic-ui --port 8081`。その後、ローカル画面を開いてアプリ内オンボーディングに従いモデルエンドポイントを接続します。

## 変更履歴

- 2026-12-22: 初回登録
