---
name: "Tiny World Builder"
genre: "other"
url: "https://github.com/jasonkneen/tiny-world-builder"
repo: "jasonkneen/tiny-world-builder"
license: "AGPL-3.0"
stars: 1675
language: "JavaScript"
created: "2026-05-10"
updated: "2026-12-31"
forks: 223
open_issues: 8
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 206139
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2126005564719374797"]
fetched_at: "2026-12-31T08:46:41.529942+00:00"
---

# Tiny World Builder

## 出来ること

- ブラウザー上でボクセル世界を作成、編集し、カメラを切り替えて探索できる。地形や素材を配置し、地形の上げ下げやペイントを行う。READMEでは、Mesh Terrain機能について、ボクセル単位で素材を塗り、地表を引き上げ・下げできると説明している。名前付きの複数セーブをブラウザー保存領域に保持できる。道路上のオブジェクトは車両の経路変更や停止を引き起こすと記載されている。

## 目的・背景

- ブラウザー内で小規模な3Dボクセル世界を構築・編集し、探索や共有を行うためのエディター。

## 依存関係

- READMEではThree.js r185とローダー・デコーダーを`vendor/three/`から自己ホストすると説明している。開発用起動にはnpmスクリプトを使用する。

## 実行条件

- README記載の方法では、開発時は`npm run dev`で起動できる。また、`index.html`を直接開く方法も記載されている。静的サイトとしてVercelまたはNetlifyへデプロイできる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して依存関係を用意し、`npm run dev`を実行する。開発サーバーを使わない場合は`index.html`を直接開く。配置はセルをクリックし、消去は`E`を押してセルをクリックする。地形の上げ下げはカーソルをセルに重ねて`R`/`F`を使う。

## 変更履歴

- 2026-12-31: 初回登録
