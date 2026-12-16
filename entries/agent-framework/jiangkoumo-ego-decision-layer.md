---
name: "ego-decision-layer"
genre: "agent-framework"
url: "https://github.com/jiangkoumo/ego-decision-layer"
repo: "jiangkoumo/ego-decision-layer"
license: "MIT"
stars: 36
language: "JavaScript"
created: "2026-09-19"
updated: "2026-12-10"
forks: 3
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 2419
archived: false
flags: ["unverified"]
risk_notes: "速度やタスク達成率などの数値はREADME記載の作者測定であり、独立した実測ではありません。READMEも一部の実行条件について未検証と記しています。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/GitTrend0x/status/2132830748084212010"]
fetched_at: "2026-12-16T15:32:14.579850+00:00"
---

# ego-decision-layer

## 出来ること

- ego liteのブラウザーAgent向けの可 pluggableな意思決定層です。既定ではJev（System One）を使い、番号付き要素表を入力として、操作（クリック、テキスト入力、選択、スクロール、待機、完了、ブロック）と対象要素を一度のリクエストで返します。READMEによると、ほかに構造化抽出、アクションキャッシュ、アクションのバッチ処理、Canvas/SVG領域へのフォールバックがあります。領域検出だけでは画像内容を解釈せず、領域判定器は注入式です。観測・実行・検証・終了条件はコードが担当します。

## 目的・背景

- READMEでは、ブラウザー操作の各段階で大規模モデルに次の操作を尋ねる方式に対し、Jevなどの意思決定モデルで操作と対象をまとめて選ぶ設計を説明しています。著者は、特定条件での処理時間やタスク結果の測定値も報告していますが、これらはREADME記載の作者測定であり、一般的な性能や成功率を保証するものではありません。Jevは文章生成や業務判断を行わず、文章作成が必要な場合は別のテキストモデルを利用する設計です。

## 依存関係

- 既定のego lite経由の利用にはego liteまたはego-browserと、ファイルに保存したTypeSafe認証情報が必要です。意思決定バックエンドはローカルまたは他のOpenAI互換バックエンドに切り替え可能とREADMEに記載されています。外部ChromeのCDPモードにはNode.js 22以降が必要です。

## 実行条件

- skills CLI、Claude Codeプラグイン、またはリポジトリをcloneしてインストールする方法がREADMEに掲載されています。既定のJevバックエンドではTypeSafe認証情報が必要です。外部Chromeを使う場合は、リモートデバッグを有効にしたChromeとNode.js 22以降が必要です。READMEには、成功条件をURLの部分文字列などで指定し、出力JSONのsuccess、url、reason、終了コードを確認する手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、まず `npx skills add jiangkoumo/ego-decision-layer` で導入し、起点URL、入力文字列、成功条件、最大手順数、操作指示を指定してCLIを実行します。例：`ego-decision-layer --url "https://en.wikipedia.org/wiki/Main_Page" --text "Jev" --until "/wiki/Jev" --steps 5 "在顶部搜索框输入 Jev 并提交"`。実行後は結果JSONの `success`、最終URL、`reason` を確認します。

## 変更履歴

- 2026-12-16: 初回登録
