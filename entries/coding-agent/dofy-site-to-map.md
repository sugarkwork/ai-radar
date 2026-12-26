---
name: "site-to-map"
genre: "coding-agent"
url: "https://github.com/dofy/site-to-map"
repo: "dofy/site-to-map"
license: "MIT"
stars: 11
language: "JavaScript"
created: "2026-11-11"
updated: "2026-11-15"
forks: 1
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 38
size_kb: 27248
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132339810886881655"]
fetched_at: "2026-12-26T19:20:10.621326+00:00"
---

# site-to-map

## 出来ること

- 個人ホームページ、リンク集、ナビゲーションサイトのカテゴリを町、リンク先を建物やクリック可能な標識などに割り当て、折り紙風の3Dマップを生成するエージェントスキル。地形はシードから生成され、海岸・島・湾・湖沼地帯など5種の世界、山・川・湖・道路・森林などを含む。建物形状37種、プロップ12種を用意。閲覧者の現地時刻に応じて照明やUI色が変化し、paper、blueprint、halftone、pixelの4仕上げを選べる。案内ツアー、視点切替、ドラッグ移動、JavaScriptなしのリンク一覧にも対応するとREADMEに記載。

## 目的・背景

- READMEによると、yahaha.netの仕組みを切り出し、`site.json`を使って任意のサイトをマップに変換できるようにしたプロジェクト。

## 依存関係

- README記載の手動実行手順では、スキルフォルダで`npm install`を実行する。READMEは、初回実行時にスクリプト依存関係をインストールすると説明している。Playwrightはページ読み取りとスクリーンショット取得に使い、ブラウザー抽出が失敗した場合は静的HTMLフォールバックを利用すると記載。

## 実行条件

- README記載の手順は、エージェントにGitHubリポジトリからスキルを導入させる方法、または`npx skills add dofy/site-to-map`による導入方法。手動実行ではNode.jsで`extract.mjs`、`build.mjs`、`check.mjs`を実行する。生成ページはES modulesを使うため、`file://`ではなくHTTP経由で開くようREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- エージェントに「`https://example.com`をsite-to-mapページにして」と依頼する。READMEの説明では、エージェントがサイトを読み、町の構成と各リンクの建物を決め、地形を生成して単体ページを作り、スクリーンショットで確認する。手動の場合はスキルフォルダで`npm install`、`node scripts/extract.mjs https://example.com extract.json`を実行し、スキーマに沿った`site.json`を用意して`node scripts/build.mjs site.json out`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
