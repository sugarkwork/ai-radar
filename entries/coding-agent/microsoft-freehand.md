---
name: "Freehand"
genre: "coding-agent"
url: "https://github.com/microsoft/FreeHand"
repo: "microsoft/FreeHand"
license: "MIT"
stars: 2986
language: "Python"
created: "2026-11-17"
updated: "2026-12-06"
forks: 224
open_issues: 77
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 11282
archived: false
flags: ["unverified"]
risk_notes: "投稿の「テレメトリなし」はREADMEで確認できないため未確認。READMEはFreehandをアルファ版でサンドボックスなしと説明し、モデルのコマンドは利用者の権限で実行され、実行前の確認はないとしている。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/yulmu_coffee/status/2129207944806052032"]
fetched_at: "2026-12-06T13:38:32.459271+00:00"
---

# Freehand

## 出来ること

- 公式READMEでは、フロンティアモデルに約200語のランタイム説明とbashツールを与え、コマンドごとのタイムアウト設定やジョブの分離実行、コンテキストの管理をモデルに委ねるエージェントハーネスと説明されている。自動コンテキスト圧縮は任意機能で、既定では無効。READMEに記載されたベンチマーク結果は作者側の報告であり、独立検証ではない。

## 目的・背景

- READMEは、従来のハーネスにある詳細な指示、固定のツール群、固定閾値での自動圧縮に対し、Freehandではモデルにシェル、メモリ、使用状況メーターを与えて判断を任せる設計思想を説明している。また、弱いモデルでは従来型ハーネスの方がよい場合があるとしている。

## 依存関係

- READMEの導入手順ではmacOSまたはLinuxが対象。インストールスクリプトはuvがなければ導入し、Freehandを専用のPython 3.12でインストールする。PyPI経由の導入はPython 3.10以上。デスクトップアプリをソースからビルドする場合はNode 22.12以上とFreehandが必要。

## 実行条件

- CLIとWebインターフェースはmacOS、Linux、およびWSL2上のLinuxで実行可能。ネイティブWindowsは未対応（coming soon）。デスクトップ版はベータで、macOS（Apple Silicon、Intel）とLinux（x64）が対象。READMEはサンドボックスがなく、モデルのコマンドが利用者の権限で実行され、確認を求めないと明記している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語READMEへのリンクがあり、README資料の日本語版が存在する。モデルが日本語の入力・出力に対応するかはREADME本文の当該記載だけでは確認できない。（出典: https://github.com/microsoft/FreeHand）

## 最短手順

- macOSまたはLinuxでREADME記載のインストール手順を実行する: `curl -LsSf https://raw.githubusercontent.com/microsoft/FreeHand/main/install.sh | sh`。次に `freehand login` でChatGPT（PlusまたはPro）またはOpenAI/AnthropicのAPIキーを使ってログインし、対象プロジェクトへ移動して `freehand` を起動する。READMEはPyPI経由の導入として `pip install freehand-ai` も記載している。

## 変更履歴

- 2026-12-06: 初回登録
