---
name: "8bitcn/ui"
genre: "other"
url: "https://github.com/TheOrcDev/8bitcn-ui"
repo: "TheOrcDev/8bitcn-ui"
license: "MIT"
language: "TypeScript"
created: "2025-03-27"
updated: "2026-12-07"
forks: 123
open_issues: 22
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 21
size_kb: 59692
archived: false
flags: ["unverified"]
risk_notes: "アクセシビリティの実用性や各コンポーネントの動作は独立検証していない。READMEに記載のない対応環境・追加の依存条件は不明。"
stars: 2099
type: "repo"
added: "2026-12-11"
first_seen: "2026-12-11"
sources: ["https://x.com/dextune/status/2121279421751398693"]
fetched_at: "2026-12-11T21:20:00.634463+00:00"
---

# 8bitcn/ui

## 出来ること

- shadcn/uiを基盤とする、コピーしてアプリに追加できるレトロ調UIコンポーネントを提供する。READMEではコンポーネントをアクセシブルと説明している。

## 目的・背景

- アプリ向けのレトロ調コンポーネントを、オープンソースで提供するプロジェクト。

## 依存関係

- READMEの使用例ではpnpm dlx shadcn@latestを使って@8bitcn/buttonを追加する。shadcn/uiを基盤としている。

## 実行条件

- READMEの使用例はpnpmが使える環境を前提とする。インポート例の@/components/ui/8bitはパスエイリアスを想定しており、READMEはプロジェクト構成に合わせてパスを変更するよう案内している。その他の実行環境条件はREADMEに記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `pnpm dlx shadcn@latest add @8bitcn/button` を実行してbuttonコンポーネントを追加し、`import { Button } from "@/components/ui/8bit";` のように読み込む。パスエイリアスが異なる場合はインポート先を調整する。

## 変更履歴

- 2026-12-11: 初回登録
