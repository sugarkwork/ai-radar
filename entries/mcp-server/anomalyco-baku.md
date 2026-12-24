---
name: "Baku"
genre: "mcp-server"
url: "https://github.com/anomalyco/baku"
repo: "anomalyco/baku"
license: "unknown"
language: "Rust"
created: "2026-12-08"
updated: "2026-12-24"
open_issues: 31
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 97719
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のライセンス表示はunknownです。商用利用条件を含むLICENSE原文は今回の入力資料では確認できません。投稿にある機能説明は投稿者の記述とREADMEの説明を区別してください。 GitHub APIでライセンスを確認できていません。"
stars: 1483
forks: 79
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/aloneyue1988/status/2135970396541194391"]
fetched_at: "2026-12-24T07:27:50.086501+00:00"
---

# Baku

## 出来ること

- READMEによると、エージェントはPsychoscriptを使ってBlenderを操作します。各ドキュメントはCPUのみのBlenderプロセスで編集し、EEVEE、Workbench、GPU Cycles、GPU画像ベイクは分離されたレンダーワーカーで処理します。`script_run`の`post`設定では、編集のコミット後に新しい.blendファイル、プレビュー画像、任意のログをまとめて出力できます。

## 目的・背景

- READMEは「No add-on, no arbitrary Python」と説明し、エージェントに制限された言語、正確なロールバック、スナップショットを提供する設計を掲げています。これらの機能説明はREADMEの記述に基づき、独立した実機検証を示すものではありません。

## 依存関係

- READMEにはBlenderを含む配布形態や、外部依存関係の完全な一覧は記載されていません。

## 実行条件

- READMEに記載された対応環境はLinux x86_64、macOS Apple silicon、Windows x64です。Blender操作はヘッドレスで行い、GPUレンダリングはGPUワーカーを使用します。CPUでのCyclesレンダリングも可能とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、公式インストーラーでBakuを導入し、`~/.local/share/baku/current/skills/baku`（Windowsは`%LOCALAPPDATA%\baku\current\skills\baku`）をエージェントのskillsフォルダーへコピーし、`ba mcp --session <一意なセッション名>`で接続する流れです。起動後は`ba --session setup session.ping`で確認し、`ba guide`、`ba --help`、`ba describe <command>`で使い方を確認できます。

## 変更履歴

- 2026-12-24: 初回登録
