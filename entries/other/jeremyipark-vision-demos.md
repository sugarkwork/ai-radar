---
name: "vision-demos"
genre: "other"
url: "https://github.com/jeremyipark/vision-demos"
flags: ["unverified"]
risk_notes: "各デモの精度、モデルAPIの料金・認証条件、必要なハードウェアは添付READMEでは確認できない。"
repo: "jeremyipark/vision-demos"
stars: 1253
forks: 206
open_issues: 3
size_kb: 7780
language: "Python"
created: "2026-09-08"
updated: "2026-12-22"
archived: false
license: "Apache-2.0"
commits_30d: 12
commits_90d: 32
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/tokufxug/status/2122865259904221318"]
fetched_at: "2026-12-23T10:18:11.969239+00:00"
---

# vision-demos

## 出来ること

- 作者の説明では、懸垂・腕立て伏せ・デッドリフトの回数や動作を分析できる。ダンスの同期度、クライミングの使用ホールド、バスケットボールのシュート結果などを扱うデモもある。

## 目的・背景

- スポーツ映像から姿勢や物体の情報を抽出し、動作の計測や可視化に利用するコンピュータビジョンの実例集。

## 依存関係

- READMEでは環境構築に environment.yml または requirements.txt を案内している。デモによって vitpose-plus-large、sam3.1、gemma-4-26b-a4b-it を使用する。

## 実行条件

- ブラウザー版は app.py で起動し、動画をアップロードする。3Dクライミングの例では深度付き動画（iPhone LiDAR）を使用する。リアルタイムデモはブラウザーとWebカメラを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリのディレクトリで `conda env create -f environment.yml` を実行する。
2. `conda activate vision-demos` で環境を有効化する。READMEには `pip install -r requirements.txt` という代替手順もある。
3. `python app.py` を実行する。
4. ブラウザーで動画をアップロードする。個別デモは各ディレクトリのREADMEを参照する。

## 変更履歴

- 2026-12-23: 初回登録
