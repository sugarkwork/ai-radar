---
name: "Nobody"
genre: "3d-motion"
url: "https://github.com/EddizEge/nobody"
flags: ["unverified"]
risk_notes: "顔の形状・皮膚・表情の数値はGemini生成ポートレートから測定したものとREADMEに記載されているが、元ポートレートと測定スクリプトはリポジトリに含まれず、測定を再現できない。READMEの説明は作者による記述で、独立した実機検証ではない。"
repo: "EddizEge/nobody"
stars: 599
forks: 101
open_issues: 0
size_kb: 3860
language: "TypeScript"
created: "2026-12-27"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/nagi_aiwatch/status/2137379600481349907"]
fetched_at: "2026-12-29T00:47:44.453605+00:00"
---

# Nobody

## 出来ること

- WebGPUで人物の顔をリアルタイム描画するブラウザページ。顔を引っ張る、視点を回す、年齢スライダーで8〜90歳の顔を変える操作に対応し、懐中電灯・水・ドライヤーのツールも使える。READMEによると、顔の変形、皮膚表現、毛髪、目、照明、水や風などをシェーダーとGPU上の計算で処理する。

## 目的・背景

- READMEでは、存在しない一人の男性を描画するデモとして説明されている。形状・皮膚・表情の数値は、Geminiが生成した8、24、58、90歳のポートレートから測定したものと作者が説明している。元画像と測定用スクリプトは公開されておらず、数値の作成過程は再現できない。

## 依存関係

- READMEによると、実行時ライブラリはなく、TypeScript、WebGPU、Web Audioを使う。ビルドにはNode.js 20.19以上の20系、または22.12以上が必要と記載されている。

## 実行条件

- READMEの手順は `npm ci` の後に `npm run dev` または `npm run build`。ビルドは約3.3 MB（gzip後約2.5 MB）の単一HTMLファイルを生成する。WebGPUを使うため、Webサーバーから開く場合はHTTPSが必要。READMEはローカルファイルからの起動も可能と記載している。作者の投稿では最新ChromeまたはEdgeのPC向け、初回読み込み30秒〜1分、メモリ約4 GBと案内されているが、これらの値は独立測定されていない。

対応言語: READMEのURLパラメーター説明では、ページの言語として英語、トルコ語、スペイン語、中国語、日本語を指定できる（`en`, `tr`, `es`, `zh`, `ja`）。（出典: https://github.com/EddizEge/nobody）
日本語対応: READMEは `?lang=ja` をページ言語として指定できると記載。日本語UIの範囲や翻訳の完全性はREADMEの該当記載だけでは不明。（出典: https://github.com/EddizEge/nobody）

## 最短手順

- リポジトリを取得し、README記載のNode.js条件を満たした環境で `npm ci`、続けて `npm run dev` を実行する。配布用HTMLを作る場合は `npm run build`。操作は顔上で左クリックしてドラッグ、顔の外でドラッグして視点回転、ホイールまたは `+` / `-` でズーム。`1`〜`3`でツールを切り替え、下部スライダーで年齢を変更する。

## 変更履歴

- 2026-12-29: 初回登録
