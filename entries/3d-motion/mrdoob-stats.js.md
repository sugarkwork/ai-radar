---
name: "stats.js"
genre: "3d-motion"
url: "https://github.com/mrdoob/stats.js"
repo: "mrdoob/stats.js"
license: "MIT"
stars: 9163
language: "JavaScript"
created: "2010-04-08"
updated: "2024-10-11"
forks: 1181
open_issues: 23
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 32620
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/BeyondTheBoxCN/status/2138802404267045134"]
fetched_at: "2027-01-01T10:03:09.875808+00:00"
---

# stats.js

## 出来ること

- FPS、フレーム描画に要したミリ秒、割り当てメモリ量、ユーザー定義パネルを表示できます。メモリ表示にはChromeの `--enable-precise-memory-info` オプションが必要です。

## 目的・背景

- コードのパフォーマンスを監視するための簡易情報表示を提供します。

## 依存関係

- 公式READMEにはnpmでの導入方法として `npm install stats.js` が記載されています。

## 実行条件

- JavaScriptのブラウザー利用例が示されています。メモリ表示にはChromeの `--enable-precise-memory-info` が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install stats.js` で導入し、`new Stats()` を作成します。`showPanel(1)` でミリ秒パネルを選び、`stats.dom` をページへ追加します。アニメーションループ内で監視対象コードを `stats.begin()` と `stats.end()` で囲み、`requestAnimationFrame(animate)` でループを開始します。

## 変更履歴

- 2027-01-01: 初回登録
