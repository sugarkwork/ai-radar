---
name: "article2media"
genre: "coding-agent"
url: "https://github.com/threerocks/article2media"
repo: "threerocks/article2media"
license: "MIT"
stars: 703
language: "JavaScript"
created: "2026-11-08"
updated: "2026-11-23"
forks: 111
open_issues: 3
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 11
size_kb: 16261
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/Ryrenz/status/2121816716191674651"]
fetched_at: "2026-12-17T12:26:28.953681+00:00"
---

# article2media

## 出来ること

- 公式READMEでは、記事や動画から長図、小紅書向けカード、公众号の組版、縦型の口播動画などを生成するClaude Code / Codex Skillsとして紹介されている。記事取得、動画の文字起こし、改写、翻訳、画像・動画生成など10個の能力を個別または組み合わせて利用する構成。READMEは各成果物に自動チェックがあるとも説明している。これらはREADME記載の機能説明で、独立した実測結果ではない。

## 目的・背景

- READMEでは、記事を複数のプラットフォーム向けに再構成する際の取得、要約・翻訳、組版、動画化の作業をまとめ、各工程を組み合わせて再利用できるようにする目的を説明している。

## 依存関係

- README記載の基本要件はNode.js 22とChrome。配音、字幕の位置合わせ、画像生成、ffmpegなど動画関連機能は任意として記載されている。

## 実行条件

- READMEの導入例は、Claude Codeプラグインのマーケットプレイス登録とプラグインのインストール後、Claude Codeで/article2mediaを呼び出す手順。Codexでは$article2mediaなどの呼び出し例がある。出力先はカレントディレクトリのarticle2media-out/<slug>/と説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例：1) `claude plugin marketplace add threerocks/article2media` 2) `claude plugin install article2media@article2media` 3) Claude Codeで `/article2media https://example.com/post 小红书` のように入力する。リポジトリ内で環境を確認する例として `bash scripts/install.sh` も掲載されている。

## 変更履歴

- 2026-12-17: 初回登録
