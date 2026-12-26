---
name: "whisper-mcp"
genre: "mcp-server"
url: "https://github.com/Chain-P/whisper-mcp"
repo: "Chain-P/whisper-mcp"
license: "MIT"
stars: 1
language: "Python"
created: "2026-08-27"
updated: "2026-08-27"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2389
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136951438597136846"]
fetched_at: "2026-12-26T23:41:14.374768+00:00"
---

# whisper-mcp

## 出来ること

- READMEによると、MCPクライアントからローカルの音声・動画ファイルを文字起こしし、検出言語とタイムスタンプ付きセグメントを返せます。SRTファイルの生成と、ffmpegによる動画への字幕焼き込みにも対応すると記載されています。

## 目的・背景

- Whisperの文字起こしをMCPサーバーとして公開し、MCPクライアントからツール呼び出しで使えるようにするプロジェクトです。READMEはクラウドAPIを使わずに処理する構成と説明しています。

## 依存関係

- README記載の推論基盤は faster-whisper、音声抽出と字幕焼き込みには ffmpeg です。実行にはPython 3.10以上と、PATH上で利用できるffmpegが必要です。CUDA対応GPUは任意で、READMEにはCPUへ自動フォールバックするとあります。

## 実行条件

- README記載の導入例は `pip install -e ".[dev]"` の後に `whisper-mcp` を実行する方法と、`uvx --from git+https://github.com/Chain-P/whisper-mcp whisper-mcp` を使う方法です。MCPクライアント側の設定にサーバーコマンド `whisper-mcp` を登録します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上とPATH上のffmpegを用意し、README記載のpipまたはuvxの方法で起動します。MCPクライアントの設定に `whisper-mcp` を登録した後、クライアントから対象ファイルの文字起こしやSRT生成を依頼します。

## 変更履歴

- 2026-12-26: 初回登録
