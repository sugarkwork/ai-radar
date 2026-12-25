---
name: "DrawPen"
genre: "other"
url: "https://github.com/DmytroVasin/DrawPen"
repo: "DmytroVasin/DrawPen"
license: "MIT"
stars: 1123
language: "JavaScript"
created: "2024-05-19"
updated: "2026-12-11"
forks: 96
open_issues: 23
commits_30d: 32
commit_cadence: "daily"
commits_90d: 66
size_kb: 65774
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136369130190385319"]
fetched_at: "2026-12-25T23:25:00.543046+00:00"
---

# DrawPen

## 出来ること

- 画面上にブラシ、ペン、図形、テキスト、蛍光ペン、レーザー、消しゴムで注釈を描けます。ツールバーやホワイトボードの表示切替、描画の消去にも対応します。

## 目的・背景

- 画面注釈用のオープンソースツールです。

## 依存関係

- READMEに依存関係の記載はありません。

## 実行条件

- READMEにはWindows、macOS、Linux向けの配布案内があります。一部のWayland環境ではセグメンテーション違反で起動することがあり、X11バックエンドで起動するか、drawpen-x11パッケージを使う回避策が記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の配布手順でインストールし、CMD/CTRL+SHIFT+Aで描画・ポインターモードを切り替えます。図形はA、R、D、O、Sなど、テキストはT、消しゴムはEで選択できます。Waylandで起動に問題がある場合は `drawpen --ozone-platform=x11` を試します。

## 変更履歴

- 2026-12-25: 初回登録
