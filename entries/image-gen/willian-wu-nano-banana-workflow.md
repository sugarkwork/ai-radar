---
name: "Nano Banana 3 图像分层剖析与联动工作台"
genre: "image-gen"
url: "https://github.com/Willian-Wu/nano-banana-workflow"
repo: "Willian-Wu/nano-banana-workflow"
license: "unknown"
stars: 9
language: "TypeScript"
created: "2026-12-12"
updated: "2026-12-12"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 4932
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・性能は独立検証していない。READMEはGemini API Paid Tier限定と記すが、モデル名・API仕様・利用条件は公式Gemini資料との照合をしていない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132822999393038339"]
fetched_at: "2026-12-26T08:49:22.050737+00:00"
---

# Nano Banana 3 图像分层剖析与联动工作台

## 出来ること

- READMEは、ローカル画像をオフラインで多層切片化し、透明レイヤーを2DキャンバスまたはZ軸方向に配置して編集できると説明している。レイヤーの移動・拡大縮小・回転、マスクの消去・復元・元画像からの補完、Undo/Redoに対応すると記載。出力形式はレイヤー付きPSD・SVG、透明PNG群を含むZIP、合成PNG、単層PNG。

## 目的・背景

- 平面画像を編集可能な複数レイヤーに分け、2D調整と3D風のZ軸分解を行うワークベンチとしてREADMEで紹介されている。内蔵デモシーンも用意されると記載。

## 依存関係

- README記載の実行環境はNode.js 20以上（Node 22推奨）とnpm 10以上。PSD出力にはag-psdを使用すると記載。

## 実行条件

- README記載の手順は、リポジトリを取得後に`npm install`、`npm run dev`を実行するもの。ローカル画像の切片化はAPIキーなしでオフライン利用できるとされる。Gemini API機能を使う場合はAPIキー設定が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startに従い、`git clone https://github.com/Willian-Wu/nano-banana-workflow.git`、`cd nano-banana-workflow`、`npm install`、`npm run dev`を実行する。起動後、ローカル画像のオフライン分層を試せる。Gemini APIを使う場合は画面設定または`.env`でキーを設定する。

## 変更履歴

- 2026-12-26: 初回登録
