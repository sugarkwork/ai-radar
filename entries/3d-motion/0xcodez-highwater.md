---
name: "Highwater"
genre: "3d-motion"
url: "https://github.com/0xCodez/highwater"
flags: ["unverified"]
risk_notes: "ライセンスの詳細は添付READMEから確定できない。CREDITS.mdへの参照あり。自然言語の対応範囲は不明。動作・再現性は未確認。 GitHub APIでライセンスを確認できていません。"
repo: "0xCodez/highwater"
stars: 2
forks: 1
open_issues: 0
size_kb: 205102
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-17"
archived: false
license: "unknown"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134835496371073530"]
fetched_at: "2026-12-21T13:13:52.505181+00:00"
---

# Highwater

## 出来ること

- READMEによると、WebGL 2で動く3Dゲーム。移動、乗り物、会話、試練、地図、音声を含む。srcにシーンや操作、public/worldに地形と形状、public/castにリグ付きキャラクターとアニメーションクリップを収録。

## 目的・背景

- 完成した3Dブラウザーゲームの構成を学び、シーンやキャラクターの実装を調べる用途に利用できる。AIによるシーン生成機能はREADMEに記載されていない。

## 依存関係

- Node.js 24、npm、WebGL 2対応ブラウザー。READMEではViteを使用し、外部ゲームサービスや必須の環境変数はないと説明している。

## 実行条件

- HTTPまたはHTTPSが必要。静的ホスティングに対応。保存データはサイトごとのブラウザー内に保持され、別端末や別ドメインには共有されない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- git clone https://github.com/0xCodez/highwater.git
cd highwater
npm ci
npm run dev

Viteが表示したURLを開く。本番ビルドは npm test、npm run build の順に実行し、npm run preview で確認する。

## 変更履歴

- 2026-12-22: 初回登録
