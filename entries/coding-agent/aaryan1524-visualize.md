---
name: "Visualize"
genre: "coding-agent"
url: "https://github.com/Aaryan1524/Visualize"
repo: "Aaryan1524/Visualize"
license: "MIT"
stars: 1112
language: "TypeScript"
created: "2026-11-11"
updated: "2026-12-06"
forks: 129
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 132265
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はTCP handshakeを含む題材を3D可視化の例に含めるが、READMEはprotocolsを2D Tactile Conceptual Studioの対象に挙げる。投稿の3D対応の一般化をREADMEに合わせて訂正。 投稿はTCP handshakeを含む例を3D生成の対象として挙げているが、READMEではプロトコル等は2Dエンジンの対象とされている。投稿にある3D対応の一般化は確認できないため、本文では2D/3Dの対象をREADMEに沿って記載。README記載の生成・検証効果は作者の説明であり、独立検証ではない。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/fhwofjow51260/status/2129189223148421129"]
fetched_at: "2026-12-06T18:39:18.145686+00:00"
---

# Visualize

## 出来ること

- 公式READMEによると、物理的な機械・装置向けの3Dカットアウェイと、アルゴリズム、データ構造、プロトコル、分散システム等向けの2Dインタラクティブ表示を生成するエージェントスキル。READMEは単独で開けるオフラインHTML、音声ガイド、テーマ切替、調整スライダー、理解度確認チャレンジ等を機能として説明している。これらの効果・検証に関する記述はREADMEの説明であり、独立実測ではない。

## 目的・背景

- 一行のプロンプトから、機械やシステムの仕組みをインタラクティブな説明として作ることを目的とする。READMEでは物理対象に3D CAD風表示、概念的な対象に2Dの触覚的な表示を使い分けるとしている。

## 依存関係

- READMEのクイックスタートではNode.js 24以上とnpm installを案内している。

## 実行条件

- Claude Code、Codex、Antigravity、およびAgent Skills互換エージェント向けとREADMEに記載。Node.js 24以上が必要。生成HTMLはオフラインで開けるとREADMEは説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順：1) Visualizeリポジトリを使うエージェントのスキルフォルダへcloneする。例としてCodexでは `git clone https://github.com/Aaryan1524/Visualize.git ~/.agents/skills/visualize && cd ~/.agents/skills/visualize && npm install`。2) 新しいセッションを開き、`$visualize explain how a V6 engine works` のように依頼する。

## 変更履歴

- 2026-12-06: 初回登録
