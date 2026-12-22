---
name: "Black Ice"
genre: "other"
url: "https://github.com/flxrnc/black-ice"
repo: "flxrnc/black-ice"
license: "unknown"
flags: ["unverified"]
risk_notes: "リポジトリのライセンスはGitHub APIでunknown。利用条件は確認できていません。 GitHub APIでライセンスを確認できていません。"
stars: 0
forks: 0
open_issues: 0
size_kb: 37798
language: "TypeScript"
created: "2026-12-21"
updated: "2026-12-21"
archived: false
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/flxrnc/status/2135162450110513261"]
fetched_at: "2026-12-22T06:18:48.631862+00:00"
---

# Black Ice

## 出来ること

- READMEでは、雪の中を歩いてキツネを追い、雪玉を転がして雪だるまに届けること、湖の氷に埋まった光を雪かきで解放することなどを紹介しています。スケートリンクの雪かき、雪上への描画、雪の天使作り、雪玉投げも案内されています。これらはREADMEの説明であり、ここでは実機での動作を確認していません。

## 目的・背景

- READMEはフィンランド語の「revontulet（キツネの火）」にまつわる伝承をゲームの着想として説明しています。

## 依存関係

- READMEによると、ゲーム部分はTypeScriptとThree.jsで作られ、ゲームエンジンと物理ライブラリは使っていません。モデル等の制作にBlenderのPythonスクリプトを使用したと説明されています。

## 実行条件

- README記載のブラウザー版の要件は、グラフィックスカードとWebGL 2対応ブラウザーです。ヘッドホンがあるとよいとされています。ソースから変更する場合はNode.js 24が必要とREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートでPython 3を使い、`python -m http.server 8000 --bind 127.0.0.1 --directory docs`を実行して、README記載のローカルURLを開きます。ゲームを変更する場合は`npm install`を一度実行した後、`npm run dev`で開発し、`npm run build`で`docs`を更新する手順がREADMEに記載されています。`docs/media`にはモデルとテクスチャの唯一のコピーがあるため保持するようREADMEが案内しています。

## 変更履歴

- 2026-12-22: 初回登録
