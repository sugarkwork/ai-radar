---
name: "SyntaxSplat"
genre: "other"
url: "https://github.com/iamvillain/SyntaxSplat"
repo: "iamvillain/SyntaxSplat"
license: "MIT"
stars: 53
language: "JavaScript"
created: "2026-11-15"
updated: "2026-11-15"
forks: 8
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 4663
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125137350707843498"]
fetched_at: "2026-12-27T23:53:03.801027+00:00"
---

# SyntaxSplat

## 出来ること

- SDFプリミティブを組み合わせた剛体パーツでシーンをコード記述し、表面を小さなbrush-stroke splatで覆って描画する。ピクセルアート表示、パーツのアニメーション、ライトや見た目の調整、現在のポーズの標準3D Gaussian Splatting形式（.ply）への書き出しに対応。

## 目的・背景

- メッシュやテクスチャを使わず、コードからGaussian splatシーンを構築するブラウザツール。READMEにはhorror、island、reefのデモシーンと、シーン作成用テンプレートが記載されている。

## 依存関係

- three.js 0.160.0をjsDelivrから読み込む。スクリーンショット用ツールにはNode、Playwright、Edgeが必要とREADMEに記載。

## 実行条件

- リポジトリのフォルダで静的ファイルサーバーを起動してブラウザで開く。file://ではmodule workersを使うため起動できない。インターネット接続、WebGL2、float textures、module workers対応ブラウザが必要。初回のsplat生成時間はシーンにより約2〜20秒で、ブラウザにキャッシュされるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- フォルダ内で `python -m http.server 8000` を実行し、ブラウザでローカルサーバーを開く。シーンを指定する場合は `?scene=<id>` を付ける。新しいシーンは `docs/AUTHORING.md` の手順に沿って作成する。

## 変更履歴

- 2026-12-28: 初回登録
