---
name: "DeskDive"
genre: "agent-framework"
url: "https://github.com/lymvista/DeskDive"
repo: "lymvista/DeskDive"
license: "Apache-2.0"
stars: 4903
language: "Rust"
created: "2026-12-15"
updated: "2026-12-21"
forks: 536
open_issues: 46
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 13190
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 測定済みAPI値はライセンスをApache-2.0としているが、公式READMEのバッジはMIT OR Apache-2.0と記載している。READMEに合わせて掲載値をMIT OR Apache-2.0とした。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RoundtableSpace/status/2134298961754337510"]
fetched_at: "2026-12-21T19:12:51.046924+00:00"
---

# DeskDive

## 出来ること

- 公式READMEでは、画面の観察、ポインターとキーボードの操作、クリック透過オーバーレイを提供すると説明されています。スタンドアロンUI、コーディングエージェント向けMCP、CLIおよびローカルACPの利用モードが記載されています。これらはREADME上の機能説明です。

## 目的・背景

- AIモデルや既存のコーディングエージェントからデスクトップを操作するための、Rust製オープンソースツールとして紹介されています。物理入力による一時停止、ローカル確認ゲート、即時停止などの安全機構もREADMEで説明されています。

## 依存関係

- READMEにはソースから導入する場合のRust 1.89以上が記載されています。LinuxでWaylandを使う場合は `--features wayland` を追加する手順です。その他の依存関係は添付READMEの範囲では確認できません。

## 実行条件

- READMEではLinux、macOS、Windowsを対応プラットフォームとして挙げています。macOSではScreen RecordingとAccessibilityの許可、Linux Waylandでは対応バックエンドの条件など、初回利用時の注意事項が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の直接導入手順は、Linux/macOSでは `curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh`、Windows PowerShellでは `irm https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.ps1 | iex` です。ソース導入は `cargo install --locked --git https://github.com/lymvista/DeskDive`（Rust 1.89以上。Linux Waylandでは `--features wayland` を追加）とされています。導入後は `deskdive ui` または `deskdive run --text-only` でスタンドアロン利用を開始できるとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
