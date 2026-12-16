---
name: "Cadra"
genre: "3d-motion"
url: "https://github.com/YASSERRMD/Cadra"
repo: "YASSERRMD/Cadra"
license: "Apache-2.0"
stars: 8
language: "TypeScript"
created: "2026-07-05"
updated: "2026-07-13"
forks: 3
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 7065
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能や再現性は作者の説明であり、独立した実機検証はしていない。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/AKhomssi/status/2132710745959989609"]
fetched_at: "2026-12-16T01:38:53.559999+00:00"
---

# Cadra

## 出来ること

- コード、MCP経由のエージェント、ビジュアルスタジオで同じシーン記述を作成し、ブラウザ上でプレビューしたり、ヘッドレスレンダリングでMP4/WebMに出力したりする3Dアニメーションのフレームワーク・スタジオ。作者は、固定フレーム時刻やシードなし乱数を使わない設計、決定的な出力を説明している。

## 目的・背景

- シーン記述を共通のDSLとして扱い、コード・エージェント・ビジュアルエディタの各経路で作成・編集できるようにする。

## 依存関係

- README記載の基盤・構成はThree.js、pnpm workspace、Turborepo。レンダリングはWebGPUを使用し、WebGL2へフォールバックすると説明されている。

## 実行条件

- READMEの導入手順は `pnpm install`、`pnpm -w build`。スタジオは `pnpm --filter studio dev` で起動する例がある。ビルド・実行に必要なNode.js等のバージョン条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pnpm install` を実行する。2. `pnpm -w build` を実行する。3. スタジオを使う場合は `pnpm --filter studio dev` を実行する。コードでシーンを作成する例では `@cadra/agent-sdk` から `scene` と `Text` を読み込み、`scene(...).composition(...).add(...).build()` でドキュメントを構築する。

## 変更履歴

- 2026-12-16: 初回登録
