---
name: "NiiVue"
genre: "other"
url: "https://github.com/niivue/niivue"
flags: ["unverified"]
risk_notes: "対象は0.x系の旧リポジトリ。READMEによると2027年1月15日にアーカイブ予定。1.0系のWebGPU描画等は移行先niivue/monoの説明であり、本リポジトリの機能として扱わない。対応自然言語と日本語対応はREADMEから確認できない。"
repo: "niivue/niivue"
stars: 510
forks: 129
open_issues: 0
size_kb: 665256
language: "TypeScript"
created: "2021-03-24"
updated: "2026-11-30"
archived: false
license: "BSD-2-Clause"
commits_30d: 0
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2136257617186197509"]
fetched_at: "2026-12-25T05:05:54.041952+00:00"
---

# NiiVue

## 出来ること

- 神経画像をブラウザーで可視化するツール。READMEではスマートフォン、タブレット、PCで動作するWebベースのビューアーとして説明されている。

## 目的・背景

- 神経画像の可視化をWebアプリに組み込むためのプロジェクト。開発はniivue/monoに移行済みで、既存の0.x系npmリリースは旧リポジトリのアーカイブ後も利用できるとREADMEに記載されている。

## 依存関係

- ローカル開発手順にはGitとnpmを使用する。Node.jsやnpmの必要バージョンは添付READMEに記載がない。

## 実行条件

- READMEではソース変更を反映する開発ページをnpm run devで起動する手順を案内している。旧リポジトリの0.x系と移行先の1.0系ではAPIと描画方式が異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 旧リポジトリの開発手順は以下のとおり。
```sh
git clone git@github.com:niivue/niivue.git
cd niivue
npm install
npm run dev
```
1.0系を利用する場合はREADMEが案内する移行先の手順を参照する。

## 変更履歴

- 2026-12-25: 初回登録
