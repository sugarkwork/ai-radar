---
name: "wobnimo"
genre: "coding-agent"
url: "https://github.com/Pouryaak/wobnimo"
repo: "Pouryaak/wobnimo"
license: "MIT"
stars: 86
language: "TypeScript"
created: "2026-10-23"
updated: "2026-11-07"
forks: 10
open_issues: 3
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 18
size_kb: 11354
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/dextune/status/2119837421919715431"]
fetched_at: "2026-11-25T19:17:50.683613+00:00"
---

# wobnimo

> 出典の確認日時: 2026-11-25 19:17 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、Webページに3Dマスコットを追加し、idle・thinking・speaking・celebratingなどの状態を設定できると説明されている。Reactコンポーネント、Vanilla JSのmount関数、カスタム要素の例がある。CLIには、マスコット形状のチェックと、正面・側面・背面・顔の拡大および10種類のムードのPNGプレビュー機能が記載されている。これらはREADME記載の機能で、独立した実機検証はしていない。

## 目的・背景

- READMEは「GIVE YOUR APP A FACE」と掲げ、アプリに表情のあるマスコットを組み込む用途を示している。

## 依存関係

- READMEには依存関係がないとの記載がある（ヒーロー画像の代替テキスト: “0 DEPENDENCIES”）。この記載の範囲や条件はREADMEだけでは確認できない。

## 実行条件

- READMEの導入例はHTML/CDN、React、Vanilla JSを示し、React例には「use client」の指定がある。npm経由の導入例は「npm i wobnimo」。詳細な対応ランタイム・バージョン条件はREADME抜粋では確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- HTMLではREADME例のように `<script type="module" src="https://cdn.jsdelivr.net/npm/wobnimo@0.2/dist/wobnimo.js"></script>` を読み込み、`<wobnimo-mascot character="mochi" state="thinking"></wobnimo-mascot>` を配置する。Reactでは `npm i wobnimo` の後、`import { Mascot } from 'wobnimo/react';` で読み込む例がある。CLIには `npx wobnimo skill`、`npx wobnimo check mascots/drift.ts`、`npx wobnimo preview mascots/drift.ts` の例が記載されている。

## 変更履歴

- 2026-12-05: 初回登録
