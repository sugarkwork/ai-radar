---
name: "Posewright"
genre: "3d-motion"
url: "https://github.com/Rightey/posewright"
repo: "Rightey/posewright"
stars: 26
forks: 6
open_issues: 1
size_kb: 3126
language: "JavaScript"
created: "2026-11-16"
updated: "2026-12-18"
archived: false
license: "GPL-3.0"
commits_30d: 6
commits_90d: 10
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2134287098392019056"]
fetched_at: "2026-12-21T19:51:55.835833+00:00"
---

# Posewright

## 出来ること

- 公式READMEによると、ブラウザ上で最大8体の人物モデルを配置し、FK／IKでポーズを編集できる。OpenPose、wireframe、depth、normal、maskなどの画像を出力でき、Export allでは関連ファイルをZIPにまとめられる。READMEは出力画像をComfyUIのControlNet入力に使う手順も説明している。これらはREADMEの機能説明であり、独立した動作確認結果ではない。

## 目的・背景

- READMEでは、Posewrightをローカルで使う3Dポーズ編集ツールとして説明している。実行時のダウンロードは不要で、人体メッシュはブラウザ内で生成されるとしている。

## 依存関係

- ソースから起動する場合はNode.jsのnpmコマンドを使い、README記載の手順は `npm install`、`npm run dev`。インストール不要の単一HTML版も案内されている。

## 実行条件

- READMEでは、単一HTML版はファイルをダウンロードしてブラウザで開けば使え、インストール、サーバー、インターネット接続は不要としている。ソースから使う場合はnpmを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHubの最新リリースから `posewright.html` をダウンロードする。
2. `posewright.html` をブラウザで開く。
3. ComfyUIで各PNGをLoad Imageに読み込み、Apply ControlNetへ接続する。READMEは、出力画像にはプリプロセッサーをかけず、Empty Latent Imageをエクスポート解像度に合わせるよう案内している。

上記は公式READMEに記載された手順。実用性や環境ごとの再現性は独立検証していない。

## 変更履歴

- 2026-12-22: 初回登録
