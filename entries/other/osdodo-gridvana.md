---
name: "Gridvana"
genre: "other"
url: "https://github.com/osdodo/gridvana"
repo: "osdodo/gridvana"
stars: 10
forks: 0
open_issues: 0
size_kb: 2015
language: "Rust"
created: "2026-08-11"
updated: "2026-11-05"
archived: false
license: "GPL-3.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120461532693950684"]
fetched_at: "2026-12-02T14:18:54.415392+00:00"
---

# Gridvana

## 出来ること

- ブラシ、消しゴム、塗りつぶし、スポイト、図形、選択範囲の変形などを使ったピクセルアート編集、レイヤーとフレームによるアニメーション編集、PNG・GIF・スプライトシートへの書き出しに対応。組み込みMCPサーバーとターミナルを通じてAIエージェントが編集セッションを開始し、操作をプレビューして共有のUndo履歴に変更を確定できる。

## 目的・背景

- 人とAIエージェントが同じピクセルグリッドで共同して、フレーム単位のアートを作成・修正するためのエディター。

## 依存関係

- READMEに依存パッケージの一覧は記載されていない。ビルド手順はCargoを使用する。

## 実行条件

- READMEではmacOS向けHomebrew Caskまたは各プラットフォーム向けReleasesからの入手を案内。ソースからビルドする場合はワークスペースで `cargo build --workspace` を実行する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSでは `brew install --cask osdodo/gridvana/gridvana` でインストールするか、Releasesから対象プラットフォーム用アーカイブを入手する。macOSでダウンロードしたアプリがブロックされた場合、READMEはFinderからControlクリックして「開く」を選ぶ手順を案内している。隔離属性を外す最終手段も記載されており、配布元を信頼できる場合に限るよう注意している。

## 変更履歴

- 2026-12-04: 初回登録
