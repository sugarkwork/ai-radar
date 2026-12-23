---
name: "Croma + TypeSafe AI"
genre: "other"
url: "https://github.com/croma-labs/croma-jev"
repo: "croma-labs/croma-jev"
flags: ["unverified"]
risk_notes: "判定精度と処理時間は独立確認していない。ルールは例示用で、専門家による調整が必要。再取得には Croma の約20クレジットを消費すると作者は説明している。"
stars: 2
forks: 0
open_issues: 0
size_kb: 3127
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-12"
archived: false
license: "MIT"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/GitTrend0x/status/2133917926897897473"]
fetched_at: "2026-12-23T11:52:42.776334+00:00"
---

# Croma + TypeSafe AI

## 出来ること

- 司法判決、公共契約、行政手続き、教育プログラムの4例を収録。Jev の回答割合をルールで判定し、確信度が不足する案件を人手確認に回す。画面でルール、判定結果、原資料へのリンクを閲覧できる。

## 目的・背景

- GovTech Hackathon 2026 向けに、コロンビアの行政記録の仕分けを例示する。README は376件のサンプルを収録すると説明している。

## 依存関係

- Node.js 22以上、pnpm。Croma と TypeSafe AI のキーを設定する。保存済みデータの表示には TypeSafe キーを使わず、ライブ入力で使用するとの説明。

## 実行条件

- `.env.example` を `.env.local` にコピーしてキーを設定する。ライブ入力の文章は TypeSafe AI に送信される。作者はページでは保存しないと説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/croma-labs/croma-jev.git`、`cd croma-jev`、`pnpm install` を実行。README のリンクからキーを取得して設定し、`pnpm dev` で起動して localhost:3021 を開く。質問やルールは `src/tracks/` で編集し、質問変更後は `pnpm decide --repreguntar`。データ再取得は任意で `pnpm decide --refrescar`。

## 変更履歴

- 2026-12-23: 初回登録
