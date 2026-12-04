---
name: "Diorama"
genre: "coding-agent"
url: "https://github.com/educlopez/diorama"
repo: "educlopez/diorama"
stars: 45
forks: 2
open_issues: 1
size_kb: 38155
language: "JavaScript"
created: "2026-10-16"
updated: "2026-11-19"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 46
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2126707694241517595"]
fetched_at: "2026-11-29T04:33:23.608209+00:00"
---

# Diorama

## 出来ること

- Diorama SVG、Worlds、Pixel、Ditherの4種類のエージェントスキルを提供する。説明をもとに、インタラクティブなSVGイラスト、人物が動くミニチュアの物語、ディザ処理したピクセルアートなどを作成し、オフラインで開ける単一HTMLにする。READMEは各スキルの描画方式や出力サイズの目安も説明している。

## 目的・背景

- UIやドキュメント向けのイラスト、ページや投稿向けのミニチュアなど、用途に応じて描画方式と表現を選べる。READMEによると、SVG、Worlds、Pixelは描画方式を共有せず、DitherはPixelのカーネルを利用する。

## 依存関係

- README記載の要件はNode.js 20以降。Worldsは導入後に一度、`npm ci --ignore-scripts --prefix <installed-worlds-folder>`を実行する。READMEはグローバルのビルドツールやAPIキーは不要としている。

## 実行条件

- Claude Codeのスキルとして導入でき、READMEではAgent Skills互換も案内している。他のエージェントでは「Use the diorama skill…」などと依頼する方法が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 例: `npx skills add educlopez/diorama --skill diorama -g`でSVGスキルを全体に導入し、エージェントに`/diorama a card-sized illustration for the build queue in our docs`のように依頼する。Worlds、Pixel、Ditherも、それぞれのスキル名を指定して導入できる。

## 変更履歴

- 2026-12-04: 初回登録
