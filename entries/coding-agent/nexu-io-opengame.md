---
name: "OpenGame"
genre: "coding-agent"
url: "https://github.com/nexu-io/opengame"
repo: "nexu-io/opengame"
license: "Apache-2.0"
stars: 6574
language: "TypeScript"
created: "2026-11-25"
updated: "2026-12-10"
forks: 995
open_issues: 162
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1800979
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明にあるゲーム生成・公開・収益化機能の実用性や再現性は独立検証していない。"
type: "repo"
added: "2026-12-10"
first_seen: "2026-12-10"
sources: ["https://x.com/Shoumya23/status/2130861262167032044"]
fetched_at: "2026-12-10T16:25:13.574374+00:00"
---

# OpenGame

## 出来ること

- 公式READMEは、OpenGameをローカルのコーディングエージェントをゲーム制作スタジオとして使うためのオープンソースプロジェクトと説明している。READMEによれば、25種類のゲームテンプレートを使ったリミックスやスタイル変更、ローカルでのStudio利用、ゲームの検査・公開向け機能を備える。これらはプロジェクトの説明であり、実用性や効果を独立に確認したものではない。

## 目的・背景

- 作者は、アイデアからゲーム制作・テスト・公開までをローカルエージェントとつなぐことを目的として掲げている。READMEには「Ship Your First $100K Game」など収益に関する宣伝文句があるが、収益実績の根拠としては確認していない。

## 依存関係

- README記載のローカル起動にはGit、Git LFS、npm、Node.js 22.18以降が必要。

## 実行条件

- READMEのQuick Startは、ローカル環境でソースを取得し、依存関係を導入してStudioをビルド・起動する手順を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順：
1. `git -c filter.lfs.process= -c filter.lfs.smudge= -c filter.lfs.required=false clone --depth 1 --single-branch --branch main https://github.com/nexu-io/opengame.git`
2. `cd opengame`
3. `git lfs install --local --skip-smudge`
4. `npm ci`
5. `npm run build:studio`
6. `npm start`
READMEによれば、カタログは起動後に閲覧でき、テンプレートのプレイやリミックス時にアセットを初回ダウンロードする。

## 変更履歴

- 2026-12-10: 初回登録
