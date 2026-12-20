---
name: "RIMKit"
genre: "3d-motion"
url: "https://github.com/tmjeong1103/RIMKit"
repo: "tmjeong1103/RIMKit"
license: "Apache-2.0"
language: "Python"
flags: ["unverified"]
risk_notes: "具体的なインストール・実行手順とOS・実行環境の条件は、確認できたREADME本文では確認できません。実機での動作は未検証です。"
stars: 114
forks: 7
open_issues: 0
size_kb: 1290380
created: "2026-08-10"
updated: "2026-11-02"
archived: false
commits_30d: 0
commits_90d: 28
commit_cadence: "monthly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/dextune/status/2122177845787230467"]
fetched_at: "2026-12-20T19:13:49.627637+00:00"
---

# RIMKit

## 出来ること

- 公式READMEによると、RIMKitはSOMAの人間動作をヒューマノイド向け全身動作へ変換します。CoRe方式で接触を考慮したリターゲティングを行い、衝突の精緻化と接地を扱うと説明されています。17種類のロボットモデルに対応し、Kimodoの`.npz`またはGEM-Xの`.pt`形式を入力できます。ブラウザー、コマンドライン、Pythonのインターフェースがあり、出力としてロボット動作の`.npz`と動画を書き出せるとREADMEに記載されています。これらはREADMEの機能説明であり、ここでは独立した動作実測を示していません。

## 目的・背景

- 人間のSOMA動作を複数のヒューマノイド向け動作へリターゲットするためのツールキットです。READMEはCoReを接触対応の全身動作リターゲティング手法として紹介し、ロボットごとに共通のパイプラインを利用できると説明しています。

## 依存関係

- READMEには、ロボットモデルの読み込み、衝突距離の評価、動作プレビューの描画にMuJoCoシミュレーターを使用するとあります。ほかの依存関係は確認できた本文からは特定できません。

## 実行条件

- 入力はKimodoの`.npz`、GEM-Xの`.pt`に対応するとREADMEにあります。BONES-SEEDのSOMA BVHは変換器を通して扱い、READMEはSOMA Uniformを推奨しています。BONES-SEEDを使う場合はライセンス済みのデータセットコピーが必要とされています。OS、必要なPython版、ハードウェア条件は確認できた本文には記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載されたCLIで利用可能な方式を確認するコマンドは`rimkit methods list`です。入力を処理する具体的な実行コマンドやインストール手順は、確認できた本文では特定できません。

## 変更履歴

- 2026-12-20: 初回登録
