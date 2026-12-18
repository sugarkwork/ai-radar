---
name: "Rig Hero"
genre: "coding-agent"
url: "https://github.com/enoch3712/rig-hero-skill"
repo: "enoch3712/rig-hero-skill"
license: "MIT"
stars: 116
language: "JavaScript"
created: "2026-11-11"
updated: "2026-12-16"
forks: 20
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 8
size_kb: 114005
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/GitTrend0x/status/2121928732235460756"]
fetched_at: "2026-12-18T20:12:18.947928+00:00"
---

# Rig Hero

## 出来ること

- READMEでは、CodexまたはClaude Codeのエージェントを使い、キャラクターの2D骨格アニメーションを作成・編集し、動きを移行してレビューするツールとして紹介されている。画像からのリグ作成、動画や文章の動きの参照、装備の切り替え、Spine 4.2形式の編集可能なファイルの書き出しなどを説明している。これらはREADMEに記載された機能・例であり、独立した動作検証ではない。

## 目的・背景

- READMEは、キャラクターの作成、既存リグへの動きの移行、参照資料の整理、レビューをエージェント経由で進める用途を示している。画像・動画・文章を参照する手順や、配置・連続性・接地の問題をレビューする例が掲載されている。

## 依存関係

- READMEによると、インストールにはNode.js 22以上が必要。メディア処理にはFFmpegとffprobeが必要。Geminiによる生成にはGEMINI_API_KEYが必要と記載されている。

## 実行条件

- README記載の基本手順は、プロジェクト内で `npx --yes github:enoch3712/rig-hero-skill#v2.0.1 init` を実行し、Codex、Claude Code、または両方を選択すること。インストール後はエージェントの新しいセッションを開始する。アカウント不要のデモは `npx --yes github:enoch3712/rig-hero-skill#v2.0.1 demo` で起動し、`rig-hero-demo/index.html` を開くとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された導入手順：1. Node.js 22以上を用意する。2. メディア処理を使う場合はFFmpegとffprobeを用意する。3. プロジェクト内で `npx --yes github:enoch3712/rig-hero-skill#v2.0.1 init` を実行する。4. 使用するエージェントを選び、質問に答えて設定する。5. 新しいエージェントセッションを開始する。アカウント不要のデモは `npx --yes github:enoch3712/rig-hero-skill#v2.0.1 demo` を実行し、生成された `rig-hero-demo/index.html` を開く。

## 変更履歴

- 2026-12-18: 初回登録
