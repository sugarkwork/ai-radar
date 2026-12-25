---
name: "Particles4All"
genre: "other"
url: "https://github.com/matsuoka-601/Particles4All"
repo: "matsuoka-601/Particles4All"
license: "MIT"
stars: 136
language: "JavaScript"
created: "2026-08-20"
updated: "2026-08-24"
forks: 9
open_issues: 7
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1852
archived: false
flags: ["unverified"]
risk_notes: "シミュレーションとレンダリングの技術詳細はREADME内でTODOとなっており、実用性や再現性は未確認です。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136235366302785863"]
fetched_at: "2026-12-25T13:50:24.851357+00:00"
---

# Particles4All

## 出来ること

- READMEによると、WebGPU上で流体と剛体を粒子として同じソルバーで扱い、浮力を実現します。異方性カーネルで流体表面を再構成し、狭い範囲のフィルターでスクリーンスペース上の表面を平滑化する構成と、表面張力の実装を説明しています。これらはREADMEに記載された機能説明で、独立した動作確認はありません。

## 目的・背景

- 粒子ベースの流体と剛体を統一した制約ソルバーで扱い、流体表面をスクリーンスペースで描画するデモです。READMEは関連手法の論文を挙げていますが、各手法の実装詳細の節はTODOです。

## 依存関係

- READMEには「No build step, no dependencies」とあり、ES modulesとWGSLを使うと記載されています。

## 実行条件

- READMEではWebGPUのためにsecure contextが必要とし、file://ではなくHTTP経由で開くよう案内しています。例として `python -m http.server 8080` を示し、ChromeまたはEdge 113以降、Safari 18以降、またはWebGPUを有効にしたFirefoxを挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得した作業ディレクトリで `python -m http.server 8080` を実行し、README記載のローカルHTTPアドレスを対応ブラウザーで開きます。操作は左ドラッグで回転、右または中ドラッグでパン、ホイールでズーム、スペースで一時停止とREADMEにあります。

## 変更履歴

- 2026-12-25: 初回登録
