---
name: "AmphionLive"
genre: "tts-audio"
url: "https://github.com/AmphionTeam/AmphionLive"
repo: "AmphionTeam/AmphionLive"
flags: ["unverified"]
risk_notes: "README記載の低遅延や無料FourHz APIの条件は独立確認していない。無料枠の上限・継続条件は添付READMEでは不明。"
stars: 479
forks: 38
open_issues: 4
size_kb: 40282
language: "Python"
created: "2026-11-12"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2133922058132389895"]
fetched_at: "2026-12-23T10:41:18.735964+00:00"
---

# AmphionLive

## 出来ること

- 発話中も音声入力を受け付け、途中で割り込みや指示変更ができる。READMEによるとClaude Code、Codex CLI、Pi、DeepSeek Harnessへの作業委任や、ブラウザーでの音声対話に対応する。AmphionLive-1.0は0.6B、1.7B、4B、9Bの4サイズが紹介されている。

## 目的・背景

- 音声対話とツール呼び出し、コーディングエージェントへの作業委任を並行して進めるためのオープンソース環境。作者は80msフレームでの音声処理を説明している。

## 依存関係

- インストーラー利用時はNode.js 22.19以上または24以上。手動ビルドにはpnpm 9以上とRustも必要。GPUサーバー利用時はLinuxとNVIDIA GPU、SSHアクセスを用いる。

## 実行条件

- 標準手順の対象はLinux x64、macOS arm64、WSL 2とWSLg。ネイティブWindows x64はDSH手動セットアップを参照。Apple Siliconでのオフライン実行もREADMEに記載。FourHz APIを利用する場合はキーが必要で、GPUは不要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 対応環境で `git clone https://github.com/AmphionTeam/AmphionLive.git && cd AmphionLive` を実行。
2. `./scripts/install.sh --dry-run` で手順を確認し、`./scripts/install.sh` を実行。Codex CLIのみなら `./scripts/install.sh --host codex` を使用。
3. `export PATH="$HOME/.local/bin:$PATH"` を実行。
4. FourHzの無料キーを取得するか、ローカルのモデル実行環境を選ぶ。詳細はREADMEのGet startedと各ホストの設定ガイドを参照。

## 変更履歴

- 2026-12-23: 初回登録
