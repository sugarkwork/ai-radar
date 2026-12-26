---
name: "pi coding agent (dockerized)"
genre: "coding-agent"
url: "https://github.com/gni/pi-coding-agent-container"
repo: "gni/pi-coding-agent-container"
license: "MIT"
stars: 57
language: "C"
created: "2026-02-07"
updated: "2026-06-11"
forks: 23
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 43
archived: false
flags: ["unverified"]
risk_notes: "READMEはこのリポジトリが保守終了し、後継のgni/agents-containerへ移行したと明記している。セキュリティ制御の実効性は独立検証されていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2136718747243078143"]
fetched_at: "2026-12-26T21:48:21.816156+00:00"
---

# pi coding agent (dockerized)

## 出来ること

- Pi coding agentをDockerコンテナで実行する。READMEには、通常の対話TUI起動、引数やプロンプトを渡す起動、llama.cppを使うオフライン設定例がある。README記載のセキュリティ構成には、GitHub CLIコマンドの制限、トークンをDocker Secret経由で扱う仕組み、Node.jsとCライブラリによるファイルアクセス制御、特権昇格用OSバイナリの削除、許可ドメインを設定したプロキシ経由の通信制御が含まれる。これらの保護効果はREADME作者の説明であり、独立検証は確認できていない。

## 目的・背景

- ローカル実行時にファイルシステムの隔離、権限の降格、永続ストレージを備えたコンテナ環境を提供する目的で作られたとREADMEに記載。READMEは本リポジトリの保守終了を告知し、より汎用的なマルチエージェント対応と強化した隔離機能を持つ後継リポジトリへの移行を案内している。

## 依存関係

- READMEでは`@earendil-works/pi-coding-agent` npmモジュールをパッケージに使用すると説明している。Docker、Make、Node.js、GitHub CLI、zonzonプロキシを使う構成が記載されている。バージョンや完全な依存一覧はREADME抜粋に記載されていない。

## 実行条件

- README記載の手順は、`.env.example`を`.env`へコピーしてGitHub tokenとGit identityを設定し、`make build`でイメージをビルド、`make run`で対話TUIを起動するもの。`make args="..." run-args`で引数やプロンプトを渡せる。READMEにはllama.cppを使うオフライン設定例もある。必要なDocker等のバージョン、OS対応範囲はREADME抜粋では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の順に、`cp .env.example .env`を実行して`.env`を設定し、`make build`でビルド、`make run`で起動する。起動引数を渡す場合は`make args="--version" run-args`のように実行する。

## 変更履歴

- 2026-12-26: 初回登録
