---
name: "Omalauncher"
genre: "coding-agent"
url: "https://github.com/SimonSchubert/omalauncher"
repo: "SimonSchubert/omalauncher"
license: "unknown"
stars: 1759
language: "Kotlin"
created: "2026-10-02"
updated: "2026-12-26"
forks: 286
open_issues: 299
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 634436
archived: false
flags: ["unverified"]
risk_notes: "添付READMEはビルド手順の途中で終わっているため、依存関係の全体やビルド条件は確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2136849523976568907"]
fetched_at: "2026-12-27T00:43:56.343911+00:00"
---

# Omalauncher

## 出来ること

- Omarchy風のテーマを適用できるAndroidホーム画面ランチャーです。オプションでproot上のArch Linux ARM環境を動かし、LinuxアプリをAndroidのタスクとして表示できます。ホーム画面の入力欄からClaude Code、Codex、Copilot、opencodeなどを選んで端末上のLinuxで起動し、入力を送れます。OWLウィジェット、LinuxとAndroidのアプリ一覧、端末の機能にアクセスする`omalauncher`コマンドもREADMEに記載されています。

## 目的・背景

- Androidのホーム画面とLinux環境をつなぎ、Linuxアプリやコーディングエージェントをスマートフォン上で使うためのランチャーです。READMEではrootなしでprootを使う構成と説明されています。

## 依存関係

- Linux環境は任意です。音声入力はAndroid側で認識し、Linuxへはテキストだけが渡るとREADMEに記載されています。ビルド手順の記載は添付READMEの末尾で途切れており、依存関係の全体は確認できません。

## 実行条件

- README記載の要件はAndroid 10以降のarm64端末です。Linuxを使わない場合も、テーマ、壁紙、Androidアプリ、コマンドを実行しないウィジェットを利用できると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- インストール後、ホーム画面下部の入力欄にアプリ名を入力して起動するか、エージェント宛ての文章を入力して送信します。入力欄にフォーカスするとLinuxアプリとAndroidアプリの候補が表示され、エージェント名をタップすると利用するエージェントを選べます。Linux環境やエージェントの導入方法の詳細は、添付READMEの範囲では確認できません。

## 変更履歴

- 2026-12-27: 初回登録
