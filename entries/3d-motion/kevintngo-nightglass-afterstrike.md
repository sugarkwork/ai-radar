---
name: "Nightglass · Afterstrike"
genre: "3d-motion"
url: "https://github.com/kevintngo/nightglass-afterstrike"
repo: "kevintngo/nightglass-afterstrike"
license: "MIT"
stars: 171
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-17"
forks: 30
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 6152
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/nagi_aiwatch/status/2133722831666229567"]
fetched_at: "2026-12-24T20:12:11.882805+00:00"
---

# Nightglass · Afterstrike

## 出来ること

- Three.jsとWebGL 2向けの11種類のキャラクターなし攻撃エフェクトを収録。編集可能なGLSL、合成ステレオ音声、タイミング付きヒットマーカーがあり、オフラインビューアで再生・停止・シーン操作ができるとREADMEに記載。ゲームに組み込む場合は、ビルドしたモジュールを使い、利用側がシーン、カメラ、描画ループを用意する。

## 目的・背景

- 攻撃エフェクトをゲームで使うか、オフラインビューアで再生・確認するためのキットとしてREADMEで案内されている。

## 依存関係

- README記載のゲーム組み込み例はthree@0.187.0を使用。ビューアのビルドにはNode.js 22.12以上が必要。

## 実行条件

- ビューア実行にはハードウェアアクセラレーションを有効にしたWebGL 2対応ブラウザーが必要。READMEの手順ではnpm ciとnpm run buildを実行し、生成されたdist/index.htmlを開く。READMEに記載された手順で実機動作を独立確認したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.12以上の環境でリポジトリを取得し、npm ci、npm run buildを実行。生成されたdist/index.htmlをWebGL 2対応ブラウザーで開く。ゲームに組み込む例ではdist/afterstrike-iii.mjsからcreatePlayerを読み込み、sceneとonHitコールバックを渡し、毎フレームattacks.update(deltaSeconds)を呼ぶ。詳しい条件とコードはREADMEの「Run the viewer」「Use an attack in a game」を参照。

## 変更履歴

- 2026-12-24: 初回登録
