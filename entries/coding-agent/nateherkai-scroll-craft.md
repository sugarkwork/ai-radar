---
name: "scroll-craft"
genre: "coding-agent"
url: "https://github.com/nateherkai/scroll-craft"
repo: "nateherkai/scroll-craft"
license: "MIT"
stars: 6727
language: "JavaScript"
created: "2026-08-22"
updated: "2026-09-30"
forks: 948
open_issues: 35
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 10220
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Yarad_ai/status/2133222306436526375"]
fetched_at: "2026-12-26T00:34:53.130550+00:00"
---

# scroll-craft

## 出来ること

- スクロール位置に同期する動画再生、固定セクション、横移動レール、段階的な見出し表示などを組み込んだWebサイト制作を支援するエージェントスキル。8種類のページ構成、独自のインタラクション、タイポグラフィ・余白・色・奥行きの設計基準を含む。ヘッドレスブラウザでスクロール時の画面変化、コントラスト、動画デコードなどを確認し、コンタクトシートを出力する機能も記載されている。これらはREADMEに記載された機能で、個別環境での実行確認を示すものではない。

## 目的・背景

- インタラクションとデザイン品質を一体として扱い、似通った構成や読みづらいスクロール演出に偏らないページ制作を目指す。READMEでは、各サイトに異なるページ構成やナビゲーション、独自の演出を持たせる方針を説明している。

## 依存関係

- READMEはNode 18以上と、フルビルドのffmpegを要件として挙げている。playwright-coreにも言及があるが、提示されたREADME本文では詳細な依存パッケージ一覧を確認できない。

## 実行条件

- Codexなどのコーディングエージェントでは、リポジトリ内の plugins/nateherk-design/skills/scroll-craft/ フォルダ一式をプロジェクトの .agents/skills/ に配置する方法が案内されている。Claude Code向けにはプラグイン導入手順も記載。リポジトリをワークスペースに置いてスキルの指示を直接読ませる方法もある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートで `node plugins/nateherk-design/skills/scroll-craft/scripts/doctor.mjs` を実行し、続けて `node plugins/nateherk-design/skills/scroll-craft/scripts/workspace.mjs --ensure` を実行する。READMEは最初にdoctorを実行するよう案内している。

## 変更履歴

- 2026-12-26: 初回登録
