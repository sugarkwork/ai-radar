---
name: "SkillUI"
genre: "coding-agent"
url: "https://github.com/amaancoderx/npxskillui"
repo: "amaancoderx/npxskillui"
license: "unknown"
stars: 2560
language: "TypeScript"
created: "2026-04-14"
updated: "2026-12-01"
forks: 266
open_issues: 8
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 302
archived: false
flags: ["unverified"]
risk_notes: "README内でバージョン情報に不整合があります。Package Infoでは最新1.3.4の最終更新を2026年4月10日とする一方、Version Historyでは1.3.4を5月8日公開と記載しています。機能や抽出結果の精度はREADME記載に基づき、独立検証していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/bkdgiffug/status/2124734186418295254"]
fetched_at: "2026-12-27T08:28:14.637453+00:00"
---

# SkillUI

## 出来ること

- READMEによると、URL、公開Gitリポジトリ、ローカルコードベースを解析して、色・タイポグラフィ・余白・コンポーネント等のデザイン情報を抽出し、Claude Codeが読み込む`CLAUDE.md`、`SKILL.md`などを生成するCLI。通常モードは静的解析、ultraモードはPlaywrightを使ったスクリーンショットや操作差分等の取得に対応すると説明されています。抽出内容や再現精度は独立検証されていません。

## 目的・背景

- 参照サイトのデザイン情報をまとめ、Claude Codeでそのデザインシステムを使ったUI制作を始めるための素材を生成する用途。READMEはこれを「Reverse-engineer any design system」と説明しています。

## 依存関係

- Node.js 18以上。ultraモードではPlaywrightとChromiumが必要です。

## 実行条件

- npmで`skillui`をグローバルインストールしてCLIを実行します。例：`skillui --url https://notion.so`。ローカル解析は`skillui --dir ./my-app`、公開リポジトリ解析は`skillui --repo https://github.com/org/repo`。ultraモードは`--mode ultra`を指定します。README記載の実行例に基づく手順で、実行確認はしていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g skillui`でインストール。2. `skillui --url <サイトURL>`を実行。3. 生成先ディレクトリで`claude`を起動し、生成されたデザイン情報を参照してUI制作を依頼します。ultraモードを使う場合は事前に`npm install playwright`と`npx playwright install chromium`を実行します。

## 変更履歴

- 2026-12-27: 初回登録
