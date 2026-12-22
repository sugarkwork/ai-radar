---
name: "LiveBook（活页课本）"
genre: "other"
url: "https://github.com/derekfuture/livebook"
repo: "derekfuture/livebook"
license: "unknown"
flags: ["unverified"]
risk_notes: "教材の正確性やREADME記載の収録数は作者側の説明で、独立には確認していません。開発手順の実用性・再現性も未確認です。 GitHub APIでライセンスを確認できていません。"
stars: 1601
forks: 314
open_issues: 4
size_kb: 245114
language: "JavaScript"
created: "2026-10-28"
updated: "2026-12-21"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2134293424496935324"]
fetched_at: "2026-12-21T18:54:16.928521+00:00"
---

# LiveBook（活页课本）

## 出来ること

- READMEは、物理の実験、化学の分子構造、地理の地球探索などを扱うインタラクティブ教材プロジェクトと説明しています。README記載では、人教版教材33冊・240枚の活页を収録し、語文・歴史・音楽・美術を扱う「山河人间」の長巻もあります。これらの収録数や学習上の効果は作者側の説明です。

## 目的・背景

- READMEは、教科ごとの教材化の范式を蓄積し、agentを利用してより多くの知識点を扱うことを目指すと説明しています。また、各活页を教科書や学科の共通認識と照合し、複数のagentで審査して公開すると述べています。審査方法や内容の正確性は独立に確認していません。

## 依存関係

- 開発にはNode.js 22.13以上が必要とREADMEに記載されています。

## 実行条件

- README記載の開発手順は、リポジトリで `npm install` を実行し、その後 `npm run dev` を実行する方法です。実行環境や手順の再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発環境では、Node.js 22.13以上を用意し、`npm install`、続けて `npm run dev` を実行します。教材を作る場合は `src/lessons/` のファイル構成を確認し、`docs/design/QUALITY.md` と対象教科の `DESIGN-<科>.md` を読むようREADMEが案内しています。

## 変更履歴

- 2026-12-22: 初回登録
