---
name: "ProcToon-3D"
genre: "3d-motion"
url: "https://github.com/zjy1325-pixel/proctoon-3d"
repo: "zjy1325-pixel/proctoon-3d"
stars: 21
forks: 3
open_issues: 0
size_kb: 821
language: "HTML"
created: "2026-12-05"
updated: "2026-12-05"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 1
commit_cadence: "monthly"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/dextune/status/2133925263473799169"]
fetched_at: "2026-12-23T11:06:51.410955+00:00"
---

# ProcToon-3D

## 出来ること

- 作者によると、手続き生成のミニチュア都市を使った物理サンドボックス。シーンへのユニットや小物の配置、JSONによるレベルの入出力、16:9・9:16の画角切替、WebM動画とPNG画像の出力に対応する。

## 目的・背景

- セルシェーディングした3Dシーンの制作と短編動画の収録をブラウザー内で行うためのスタジオ。READMEでは外部3Dモデルやテクスチャを必要としない都市生成を紹介している。

## 依存関係

- READMEではThree.js、TypeScript、Vite、Vitestを使用すると説明している。単一HTML版はNode.jsのインストール不要。

## 実行条件

- 単一HTML版は最新のブラウザーを想定。開発版はGit、Node.js、npmを使用する。Node.jsの必要バージョンはREADMEに記載がない。MITライセンスと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのv0.3.0向け手順では、public/studio-standalone.html をブラウザーで開く。開発版は git clone https://github.com/zjy1325-pixel/proctoon-3d.git で取得し、proctoon-3d に移動して npm install、npm run dev を実行する。テストは npm test、ビルドは npm run build。収録時は画角を選び、H キーでUIを非表示にする。

## 変更履歴

- 2026-12-23: 初回登録
