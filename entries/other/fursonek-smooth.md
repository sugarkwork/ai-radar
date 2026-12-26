---
name: "Smooth"
genre: "other"
url: "https://github.com/fursonek/smooth"
repo: "fursonek/smooth"
license: "GPL-3.0"
stars: 2974
language: "Rust"
created: "2026-12-24"
updated: "2026-12-25"
forks: 264
open_issues: 261
commits_30d: 73
commit_cadence: "daily"
commits_90d: 73
size_kb: 4794
archived: false
flags: ["unverified"]
risk_notes: "READMEでは状態を「0.5, early」とし、Windows 11 build 26300の1ビルドで動作したと記載。README記載の対応条件はWindows 11 x64。日本語UI対応は確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RoundtableSpace/status/2136571434667528400"]
fetched_at: "2026-12-26T02:22:14.295262+00:00"
---

# Smooth

## 出来ること

- Windows 11のタスクバー、スタートメニュー、Alt+Tab、クイック設定を置き換えるRust製シェル。アプリやシステム情報を表示するバー、クリップボード履歴、スクリーンショット、検索、ウィンドウ切り替えなどを備えるとREADMEに記載。

## 目的・背景

- システムの一部を置き換えてもタスクバーを失わないことを重視し、終了・クラッシュ時に復元する監視プロセスや`smooth --restore`を用意するとREADMEに説明されている。

## 依存関係

- 自分でビルドする場合、RustとVisual Studio C++ build toolsが必要。README記載。

## 実行条件

- Windows 11 x64が必要。READMEによると、これまでに動作したのはWindows build 26300の1ビルド。

対応言語: READMEが明記するUI言語は英語とポーランド語。（出典: https://github.com/fursonek/smooth）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのlatest releaseから`smooth.exe`を取得し、まず`smooth.exe --try`で通常のタスクバーと並べて試せる。通常起動は`smooth.exe`、インストールは`smooth.exe --install`。自分でビルドする場合は`cargo build --release`。

## 変更履歴

- 2026-12-26: 初回登録
