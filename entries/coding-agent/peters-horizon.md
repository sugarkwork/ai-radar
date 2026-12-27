---
name: "Horizon"
genre: "coding-agent"
url: "https://github.com/peters/horizon"
repo: "peters/horizon"
license: "MIT"
stars: 750
language: "Rust"
created: "2026-03-15"
updated: "2026-12-27"
forks: 33
open_issues: 12
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 59644
archived: false
flags: ["unverified"]
risk_notes: "READMEはmainブランチの説明で、2026年8月の最新リリース v0.2.7 はmainより2,000コミット以上古く、Device Sync、ブラウザーパネル、マシン一覧、Deviceパネル、キャスト機能を含まないと記載されています。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131334602312814975"]
fetched_at: "2026-12-27T17:57:30.993392+00:00"
---

# Horizon

## 出来ること

- 端末、コーディングエージェント、ブラウザー、SSHホスト、リモートデスクトップなどを、無限キャンバス上に配置するパネルとして扱います。ワークスペースでパネルをまとめ、再起動後も配置やエージェントの会話を引き継ぐとREADMEは説明しています。複数端末から同じボードを開くDevice Syncも案内されています。

## 目的・背景

- タブや固定タイルではなく、プロジェクトごとのワークスペースと自由配置のパネルで、実行中の作業を俯瞰しながら操作するためのツールです。

## 依存関係

- ソースからビルドする場合、READMEはGit LFS、CMake、Rust 1.95以降を要件として挙げています。x86_64ではNASM 2.15以降、Linuxでは追加のシステムパッケージも必要です。

## 実行条件

- README記載のリリース配布はLinux x64とmacOS（Apple silicon、Intel）向けで、macOS/Linux x64ではHomebrew導入も案内されています。Linux配布物にはglibc 2.39以降が必要です。macOS向け配布物は署名されていないとREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースから使う場合は、`git clone https://github.com/peters/horizon.git`、`cd horizon`、`git lfs install`、`git lfs pull`の後に`./horizon`を実行します。READMEによると、最後のコマンドがビルドして起動します。リリース版はHomebrewで導入するか、対応するアーカイブを取得して展開し、`./horizon`を起動します。

## 変更履歴

- 2026-12-27: 初回登録
