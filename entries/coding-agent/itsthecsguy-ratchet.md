---
name: "Ratchet"
genre: "coding-agent"
url: "https://github.com/itsthecsguy/ratchet"
repo: "itsthecsguy/ratchet"
license: "MIT"
stars: 605
language: "Rust"
created: "2026-11-28"
updated: "2026-12-19"
forks: 39
open_issues: 3
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4092
archived: false
flags: ["unverified"]
risk_notes: "約22 msのlint時間、約1.8 msのフック処理時間、約4 MBのバイナリサイズ、および各ハーネスでの動作はREADME上の説明であり、独立した実測・動作確認はしていない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/KOF97AI/status/2135409493710426522"]
fetched_at: "2026-12-23T01:27:42.474470+00:00"
---

# Ratchet

## 出来ること

- READMEによると、CLAUDE.md、AGENTS.md、SKILL.mdなどのガードレールをlintし、シェルコマンド、ファイルの読み書き、MCPや各種ツール呼び出しをルールに基づいて制御する。ルールの強制レベルはshadow、warn、ask、enforce。READMEはClaude Code、Antigravity、Codex CLI、Cursorなど9種のコーディングエージェント環境に対応すると説明している。

## 目的・背景

- 自然言語の指示ファイルに書かれたルールのうち、決定的に判定できるものをルール化し、lintとツール呼び出し時のフックで検査・制御する設計。READMEは、執行にLLMを使わず、オフラインで動作しAPIキーを必要としないと説明している。

## 依存関係

- READMEでは単一のRustバイナリとして配布し、オフライン利用とAPIキー不要を説明している。ソースからのインストールにはRust 1.85以上が必要。

## 実行条件

- READMEにある導入経路はHomebrew（macOS・Linux）、cargo-binstall、crates.ioからのビルド、Linux x86_64/arm64およびmacOS arm64/x86_64向けインストーラー、Windows x86_64向けPowerShellインストーラー。エージェント連携は対応ハーネスのネイティブフックを利用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例：1) READMEのInstall & Updateにある方法でRatchetを導入する。2) `ratchet lint` で既存の指示ファイルやSkillを検査する。3) `ratchet setup` を実行し、提示されるルールの導入レベルを選択してフックを同期する。非ブロッキングで試す場合は `ratchet setup --level warn` または `--level shadow` を指定する。コマンドの判定を試すには `ratchet try "npm install lodash"` を使う。

## 変更履歴

- 2026-12-23: 初回登録
