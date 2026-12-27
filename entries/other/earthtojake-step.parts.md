---
name: "step.parts"
genre: "other"
url: "https://github.com/earthtojake/step.parts"
repo: "earthtojake/step.parts"
license: "MIT"
stars: 491
language: "TypeScript"
created: "2026-05-08"
updated: "2026-12-11"
forks: 65
open_issues: 2
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 8068
archived: false
flags: ["unverified"]
risk_notes: "部品ファイルは第三者由来・改変・生成物を含み、リポジトリのMITライセンスがそれらの部品ファイルを再許諾するものではない。個々の部品のライセンス・帰属条件はTHIRD_PARTY_NOTICES.mdで確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/hsianghui/status/2131350962627649618"]
fetched_at: "2026-12-27T18:13:21.774877+00:00"
---

# step.parts

## 出来ること

- CADアセンブリ、ロボット製作、電子機器レイアウト、機械試作向けのSTEP部品を検索できる。ねじ・ナット等の締結部品、押出材・ブラケット、ベアリング・歯車、開発ボード・コネクタ、サーボ・モーター等を収録。各カタログ項目はSTEPファイル、人手で作成されたメタデータ、生成プレビューを組み合わせる。公開APIで検索・絞り込み・ページング等ができる。

## 目的・背景

- CADプロジェクトで使えるオープンソースSTEP部品の検索可能なディレクトリを提供する。

## 依存関係

- ローカル開発ではNode.js 22.5以上を使用し、npm install後にnpm run devで起動する手順がREADMEにある。

## 実行条件

- リポジトリのローカル開発環境について、Node.js 22.5以上とnpmを記載。公開APIは https://api.step.parts/v1 配下。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開APIの検索例として、`https://api.step.parts/v1/parts?q=M3&tag=screw&page=2`、カテゴリ等による絞り込み例として`https://api.step.parts/v1/parts?category=fastener&family=socket-head-cap-screw&standard=ISO%204762`がREADMEに記載されている。

## 変更履歴

- 2026-12-27: 初回登録
