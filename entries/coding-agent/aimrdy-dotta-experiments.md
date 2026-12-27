---
name: "dotta-experiments"
genre: "coding-agent"
url: "https://github.com/aimrdy/dotta-experiments"
flags: ["unverified"]
risk_notes: "READMEではWindowsでテスト済みとされ、macOS/Linuxは動作する見込みとの記述にとどまる。実用・再現性は独立確認していない。"
repo: "aimrdy/dotta-experiments"
stars: 361
forks: 16
open_issues: 1
size_kb: 8660
language: "JavaScript"
created: "2026-12-24"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Ryrenz/status/2136765231913148760"]
fetched_at: "2026-12-27T00:44:46.658421+00:00"
---

# dotta-experiments

## 出来ること

- Claude Codeなどのエージェントに依頼して、実際の3Dモデルを作成し、複数方向から見て修正するためのスキルを提供する。カタナ、ピストル、F-35の作例があり、ブラウザー上で回転・ズームできる。READMEではWebGPUとThree.jsを使用すると説明されている。

## 目的・背景

- 実物の3Dオブジェクトを、鮮明で詳細なピクセルアート風に表示・制作することを目的とする。

## 依存関係

- Node.js 20.19以上、WebGPU対応のChromeまたはEdgeが必要。Windows向けデスクトップアプリは任意でRustが必要。

## 実行条件

- READMEではWindowsでテスト済みと記載。macOSとLinuxでも動作する見込みとされているが、問題が起きる可能性も明記されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`node skills/dotta-experiments/scripts/new-project.mjs my-project "My Project"`を実行。その後、生成されたプロジェクトで`npm install`、`npm run dev`を実行し、ブラウザーで開く。エージェントを使う場合は、リポジトリURLを渡してスキルをインストールするよう依頼する方法も記載されている。

## 変更履歴

- 2026-12-27: 初回登録
