---
name: "Self Media Skills"
genre: "coding-agent"
url: "https://github.com/yanhua1010/self-media-content-workflow"
repo: "yanhua1010/self-media-content-workflow"
flags: ["unverified"]
risk_notes: "機能説明と導入手順はリポジトリ作者のREADME記載。こちらではインストールや実運用を確認しておらず、実用性・再現性は未確認。"
stars: 790
forks: 120
open_issues: 2
size_kb: 8640
language: "JavaScript"
created: "2026-07-22"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 42
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:30:21.534989+00:00"
---

# Self Media Skills

## 出来ること

- READMEによると、企画・戦略・トレンド調査・プラットフォーム別コピー・短尺動画・分析・納品・投稿支援を扱う、ツール非依存のエージェントスキル集。承認ゲートを設け、既定では下書きや投稿パッケージを作成し、自動投稿はしないと説明されている。これは作者の説明で、独立した動作確認ではない。

## 目的・背景

- READMEは、SNSコンテンツの企画から調査、制作、配信準備、振り返りまでをモジュール化して扱う構成を説明している。投稿にある「40プロジェクトをまとめたもの」と同じ内容かは、READMEから確認できない。

## 依存関係

- READMEの導入説明では、Claude Code向け手順はNode.js不要、他のエージェント向けのskills CLI手順はNode.jsが必要とされている。

## 実行条件

- README記載の導入方法は、Claude Codeでは `/plugin marketplace add yanhua1010/self-media-content-workflow` と `/plugin install self-media-suite@self-media`。他のエージェントでは `npx skills add yanhua1010/self-media-content-workflow` を使い、ユーザー共通領域への導入には `-g` を付ける。エージェントごとの呼び出し構文は異なるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Claude Codeではマーケットプレイスを追加して `self-media-suite@self-media` をインストールする。他のエージェントではNode.jsを用意し、`npx skills add yanhua1010/self-media-content-workflow` を実行する。導入後は例として `Use $self-media-content-workflow to turn this product-failure story into an X thread and a Xiaohongshu carousel.` のように依頼する。実際の導入・実行結果は未確認。

## 変更履歴

- 2026-12-22: 初回登録
