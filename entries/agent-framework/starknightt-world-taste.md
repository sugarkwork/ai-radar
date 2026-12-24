---
name: "world-taste"
genre: "agent-framework"
url: "https://github.com/StarKnightt/world-taste"
repo: "StarKnightt/world-taste"
license: "MIT"
stars: 471
language: "JavaScript"
created: "2026-11-17"
updated: "2026-12-24"
forks: 61
open_issues: 3
commits_30d: 46
commit_cadence: "daily"
commits_90d: 51
size_kb: 10270
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/0xclayo/status/2135860446355767718"]
fetched_at: "2026-12-24T18:28:44.617207+00:00"
---

# world-taste

## 出来ること

- READMEでは、three.js、react-three-fiber、WebGPUを使うブラウザ上の3D世界やゲーム、環境、ジオラマ、映像的なライドの制作を支援するAgent Skillと説明されています。地形、空・光、水、草木、プロップ、キャラクター、音声などを順に構築し、固定カメラからの画面を参照写真と比較する手順を含みます。WebGPUモジュール群、谷のテンプレート、参照写真取得・撮影・画面検査用スクリプトも収録されています。品質向上に関する効果はREADMEの作者説明であり、独立実測ではありません。

## 目的・背景

- 作者は、ブラウザ3D制作で平坦な光や不自然な素材感、空中のカメラなどが生じやすい課題に対し、制作方針の選択、実在場所の参照写真収集、段階的な構築、固定カメラによる比較と修正を行う手順をまとめたと説明しています。

## 依存関係

- README記載の画面検査にはプロジェクト内のPlaywrightが必要で、Chromeのインストール済み環境も利用可能とされています。テンプレートの手順ではpnpm installとPlaywright Chromiumの導入を案内しています。参照写真取得スクリプトはWikimedia Commonsへ接続するとREADMEに記載されています。

## 実行条件

- READMEでは、Agent Skills対応エージェントで利用できると記載されています。Skillをエージェントのskillsフォルダーへコピーするか、`npx skills add StarKnightt/world-taste`で導入します。テンプレートを使う場合はNode.jsスクリプト、pnpm、開発サーバー、PlaywrightまたはChromeが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npx skills add StarKnightt/world-taste`で導入し、エージェントに作りたい3D世界を依頼します。テンプレートから開始する場合は、README記載の手順で`new-world.mjs`を実行し、依存関係を導入、参照写真を計画・取得して開発サーバーを起動します。制作後にビルドと撮影を行い、`world-check.mjs`で固定カメラの画面検査を実行します。

## 変更履歴

- 2026-12-24: 初回登録
