---
name: "Dungeon Design Patterns"
genre: "other"
url: "https://github.com/ChenZhu50/dungeon-design-patterns"
repo: "ChenZhu50/dungeon-design-patterns"
license: "unknown"
stars: 179
language: "JavaScript"
created: "2026-12-09"
updated: "2026-12-11"
forks: 6
open_issues: 12
commits_30d: 22
commit_cadence: "daily"
commits_90d: 22
size_kb: 11312
archived: false
flags: ["unverified"]
risk_notes: "READMEはMITバッジを掲示している一方、取得済みのREADME本文はライセンス節の冒頭までで条件を確認できず、API測定でもライセンスは不明。ライセンス条件は未確認。READMEの説明する機能・教材内容は独立検証されていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2136796423119147121"]
fetched_at: "2026-12-27T00:44:41.526419+00:00"
---

# Dungeon Design Patterns

## 出来ること

- Kotlinの設計パターン学習用に、5週間の進行計画と3D戦棋ダンジョンの教材構成を提供する。READMEでは、簡単な工場、戦略、装飾、責任連鎖など16パターンと5つのオブジェクト指向設計原則を扱うとしている。3DプレビューはThree.jsとKayKit GLBを使用する構成と説明されている。

## 目的・背景

- 孤立した小さなサンプルを個別に学ぶ形式を避け、ゲームの武器、符文、戦闘、地形などに設計パターンを組み込んで学べる教材を目指すとREADMEで説明している。AIコーディングエージェントに段階的な課題とレビューを担わせるための指示ファイルも含む。

## 依存関係

- README記載の前提はJDK 17以上、Node.js 18以上、およびワークスペース規則に対応するAIプログラミング支援ツール。Three.js 0.164.1はimport map経由でCDNから読み込むと記載されている。

## 実行条件

- プレビュー起動は `node trailer/server.mjs`（既定ポート8766）、教材側の3Dフロントエンドは `node dungeon-3d-showcase/server.mjs`（既定ポート8765）。READMEはローカル実行でNode.js 18以上を要求し、ブラウザのハードウェアアクセラレーションとWebGLを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して `cd dungeon-design-patterns` の後、`node trailer/server.mjs` を実行し、ブラウザでローカルプレビューを開く。コースを始める場合はリポジトリのルートをAIプログラミングツールのワークスペースとして開き、README記載のWeek 1開始メッセージを送る。

## 変更履歴

- 2026-12-27: 初回登録
