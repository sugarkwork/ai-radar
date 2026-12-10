---
name: "Advocaat"
genre: "other"
url: "https://github.com/pithings/advocaat"
repo: "pithings/advocaat"
license: "MIT"
stars: 108
language: "TypeScript"
created: "2026-09-16"
updated: "2026-12-07"
forks: 6
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 35
size_kb: 1869
archived: false
flags: ["unverified"]
risk_notes: "結果の精度や実用性は独立検証していない。READMEは画像・Box機能を実験的とし、形式・回答・制限がリリース間で変わり得ること、Jev 1.13以降（Boxは1.14）が必要でAI Gateway非対応と記載している。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/GitTrend0x/status/2130656319111671880"]
fetched_at: "2026-12-10T12:26:49.178286+00:00"
---

# Advocaat

## 出来ること

- TypeSafe Jevを利用する型安全なTypeScriptクライアント。READMEの例では、同じデータへの分類、はい・いいえ判定、深刻度評価を1回のask呼び出しでまとめ、choice、boolean、chance、score、boxなどの回答を取得する。

## 目的・背景

- 質問ごとに別々の呼び出しを行う方法に加え、複数の質問を同一データについて1回のリクエストにまとめる方法を提供する。READMEは、コーディングエージェント向けに質問設計とaskの使い方を教えるAgent skillも案内している。

## 依存関係

- READMEにTypeSafe Jevを利用するとある。APIキーをTYPESAFE_API_KEY環境変数に設定する手順が掲載されている。画像・Box機能にはJev 1.13以降（Boxは1.14）が必要とされる。

## 実行条件

- TypeScriptの利用例を掲載。READMEのQuick startでは npx nypm i advocaat でインストールし、TYPESAFE_API_KEYを設定して使用する。画像・Box機能は実験的で、READMEによればAI Gatewayでは利用できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) `npx nypm i advocaat` でインストールする。2) `TYPESAFE_API_KEY` にTypeSafe APIキーを設定する。3) `import { ask } from "advocaat"` とし、対象データと質問を `ask(state, { ... })` に渡す。複数質問は同じ呼び出しにまとめられる。

## 変更履歴

- 2026-12-10: 初回登録
