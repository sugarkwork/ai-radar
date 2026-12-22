---
name: "iosmux"
genre: "mcp-server"
url: "https://github.com/minpeter/iosmux"
repo: "minpeter/iosmux"
license: "MIT"
stars: 26
language: "Rust"
created: "2026-12-20"
updated: "2026-12-20"
forks: 2
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 5015
archived: false
flags: ["unverified"]
risk_notes: "性能値は作者の報告。記載された測定環境以外での性能は不明。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134882696430264808"]
fetched_at: "2026-12-21T07:21:24.853499+00:00"
---

# iosmux

## 出来ること

- Appleアプリのビルド、起動、画面・アクセシビリティツリーの確認を統合するMCPサーバー。標準プロファイルは15ツール、fullは49ツール。SSH経由のMacビルド、実機操作、UIフロー縮小、表示品質検査を扱う。

## 目的・背景

- Linux上のコーディングエージェントからAppleアプリを開発・検査する際の複数ツールの操作を統合する。作者はクロスプロセスのflockとTTLリースによる並列処理の調整を説明している。

## 依存関係

- Rustで実装。実行経路に応じてx86sim、SSH・rsync・xcodebuild、agent-iphone、go-iosなどを利用する。READMEによれば外部ツールは別プロセスで呼び出す。

## 実行条件

- Linux x86_64、Linux ARM64、Apple Silicon macOSの実行経路を記載。LinuxからのXcodeソースビルドにはリモートMacへのSSH接続が必要。シミュレーターや実機操作に必要な外部ツールは経路ごとに異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/minpeter/iosmux.git
cd iosmux
cargo build --release
cp target/release/iosmux ~/.local/bin/iosmux
iosmux init
iosmux doctor

stdio MCPクライアントに command: iosmux、args: ["mcp"] を設定する。

## 変更履歴

- 2026-12-22: 初回登録
