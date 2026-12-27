---
name: "ChatGPT Multi-Account Desktop Launcher"
genre: "coding-agent"
url: "https://github.com/ccheney/chatgpt-multi-account"
repo: "ccheney/chatgpt-multi-account"
license: "MIT"
stars: 31
language: "Shell"
created: "2026-06-26"
updated: "2026-10-26"
forks: 7
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 40
archived: false
flags: ["unverified"]
risk_notes: "READMEは本ツールを「unsupported local workaround」と説明している。投稿は「各アカウントのログイン情報とローカル履歴は既定で独立」と述べており、READMEも既定では分離と説明するが、履歴共有を有効にすると一部のプロジェクト・チャット履歴を共有する。実機での動作は独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ganfanren_ai/status/2132150189301563495"]
fetched_at: "2026-12-27T01:42:12.533426+00:00"
---

# ChatGPT Multi-Account Desktop Launcher

## 出来ること

- macOSでChatGPTデスクトップアプリと旧Codexデスクトップアプリの追加ウィンドウを起動し、別のOAuthアカウントを使えるようにする。複数アカウントの起動、名前付きアカウント、任意のアプリ配置先の指定に対応するとREADMEに記載。追加アカウントは既定で別のCodexホームとChromiumプロファイルを使う。

## 目的・背景

- 通常のデスクトップアプリに追加アカウント用の実行環境を用意する、README記載のローカル回避策。READMEではunsupportedと明記されている。

## 依存関係

- READMEのQuick Startに、macOS、Bash（システムの`/bin/bash`可）、Codex CLIを含むインストール済みChatGPT/Codexデスクトップアプリ、既存の`~/.codex`ホームが必要とある。

## 実行条件

- 通常のアプリを開いて先にサインインしてから、ランチャーを実行する。READMEは最新版リリースからスクリプトを取得し、実行権限を付与、`--dry-run`で確認して通常実行する手順を掲載。追加アカウントの初回起動後、そのウィンドウで別アカウントにサインインする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのlatest releaseから`codex-multi-account.sh`を取得する。2. `chmod +x ./codex-multi-account.sh`を実行する。3. `./codex-multi-account.sh --dry-run`で確認する。4. `./codex-multi-account.sh`を実行し、開いたウィンドウで追加アカウントにサインインする。複数起動は`--accounts 5`、名前指定は`--account work`。履歴共有は`--symlink-history`で明示的に有効化する。

## 変更履歴

- 2026-12-27: 初回登録
