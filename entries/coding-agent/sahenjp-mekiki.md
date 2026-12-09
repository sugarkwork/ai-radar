---
name: "mekiki"
genre: "coding-agent"
url: "https://github.com/sahenjp/mekiki"
repo: "sahenjp/mekiki"
license: "MIT"
stars: 116
language: "Rust"
created: "2026-12-04"
updated: "2026-12-09"
forks: 4
open_issues: 2
commits_30d: 36
commit_cadence: "daily"
commits_90d: 36
size_kb: 806
archived: false
flags: ["unverified"]
risk_notes: "投稿にある最大8並列、Stars・License・Release・Downloads・Transitive Deps・CVEs・OpenSSF Scorecardによる比較、ツリー・マニフェスト・changelog・issueの確認、古い・重い・archivedなライブラリの検索については、添付READMEでは確認できません。READMEに記載がないことは反証ではなく、これらの詳細や実用性は未確認です。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/sahenjpn/status/2130286902020620667"]
fetched_at: "2026-12-09T21:39:19.636125+00:00"
---

# mekiki

## 出来ること

- 公式READMEは、AIエージェントがパッケージをインストールする前の確認、候補リポジトリの比較、Cargo.lockの依存監査を例示しています。また `npm install lodahs` をmekikiのhookがブロックする例を示しています。これらはREADMEに記載された機能・例であり、独立した動作確認ではありません。

## 目的・背景

- READMEは「AIが怪しいパッケージを導入する前に止める」ことを掲げ、AIエージェントのインストール前にパッケージの実在と安全性をチェックするツールと説明しています。秘密情報を外部送信させないという説明もREADMEにあります。

## 依存関係

- READMEに記載された導入方法は `cargo binstall mekiki` と `cargo install mekiki` です。個別の依存ライブラリは添付READMEから確認できません。

## 実行条件

- READMEはClaude Code、Codex、Cursor向けの導入プロンプトを掲載し、GitHub Releasesの配布対象としてLinux、macOS、Windowsを挙げています。実行環境の詳細要件は添付READMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順例は `cargo binstall mekiki` でインストールし、`mekiki doctor` を実行するものです。READMEには続けて `mekiki setup --client claude-code` と `mekiki setup --hook` の表示内容を設定に反映し、`echo 'npm install lodahs' | mekiki hook` が終了コード2でブロックされることを確認するプロンプト例もあります。実行・動作確認はしていません。

## 変更履歴

- 2026-12-09: 初回登録
