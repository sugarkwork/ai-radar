---
name: "Pixel-Art Potion Liquid Slosh Lab"
genre: "other"
url: "https://github.com/kumi0708/pixel-art-liquid-slosh-lab"
repo: "kumi0708/pixel-art-liquid-slosh-lab"
stars: 1
forks: 0
open_issues: 0
size_kb: 957
language: "JavaScript"
created: "2026-11-28"
updated: "2026-12-08"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2135842895303459123"]
fetched_at: "2026-12-24T09:50:05.417334+00:00"
---

# Pixel-Art Potion Liquid Slosh Lab

## 出来ること

- ブラウザ上で瓶をドラッグしたり棚を叩いたりして、ピクセルアートの液体の揺れを操作できる。READMEによると、瓶の絵は回転させず、固定マスク内の液体ピクセルを毎フレーム分類して描画する。バネ周波数や減衰比、充填率などを画面上で調整できる。

## 目的・背景

- 液面の傾きや上下動を2つの減衰バネで表現し、液体の量をピクセル数で維持する手法を示すラボ。READMEはSpriteCookの記事で紹介されたGodot実装の手法をWeb向けに組み直したと説明している。

## 依存関係

- READMEでは、依存ライブラリなしのJavaScriptとCanvas 2Dを使用すると説明している。

## 実行条件

- ビルド不要。ES Modulesを使うため静的サーバ経由で開く。README記載の手順は `node tools/serve.mjs 8080` を実行し、ブラウザでローカルページを開くこと。Node.jsの具体的な対応バージョンはREADMEに記載がない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得し、ルートで `node tools/serve.mjs 8080` を実行して、表示されたローカルページをブラウザで開く。瓶をドラッグして揺れを確認できる。

## 変更履歴

- 2026-12-24: 初回登録
