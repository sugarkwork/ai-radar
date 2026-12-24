---
name: "BetterSPICE"
genre: "other"
url: "https://github.com/arwidcool/BetterSPICE"
repo: "arwidcool/BetterSPICE"
license: "unknown"
stars: 867
language: "Rust"
created: "2026-11-07"
updated: "2026-12-17"
forks: 74
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1421847
archived: false
flags: ["unverified"]
risk_notes: "READMEは「Free and open source」と記載していますが、測定情報ではライセンスを特定できません。ライセンス条件は不明です。README中の精度・モデル数・動作速度などの数値はREADME上の記載であり、ここでは独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AKhomssi/status/2133985143836528779"]
fetched_at: "2026-12-24T06:27:31.593714+00:00"
---

# BetterSPICE

## 出来ること

- READMEによると、回路図を描きながら電圧・電流を確認でき、同じ回路図で過渡・AC・DC解析を実行できます。マイクロコントローラーを回路内で動かす機能や、EasyEDA Pro回路図の読み込みにも言及されています。

## 目的・背景

- READMEでは、作図中の回路の動作をライブ表示し、必要に応じてngspiceと照合した解析を実行する回路シミュレーターとして紹介されています。

## 依存関係

- READMEではライブエンジンをRustで実装し、WebAssemblyにコンパイルすると説明しています。デスクトップ版はネイティブ実行にも対応すると記載されています。詳細な依存関係一覧は確認できません。

## 実行条件

- README記載の対応先はWindows、macOS（Apple Silicon）、Ubuntu、Arch、NixOSです。ブラウザー版も案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従うと、回路に電源とグラウンドを置くとライブ表示が始まり、F5で過渡・AC・DC解析を実行できます。

## 変更履歴

- 2026-12-24: 初回登録
