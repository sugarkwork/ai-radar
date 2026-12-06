---
name: "Game Assets Maker"
genre: "image-gen"
url: "https://github.com/hyhy111/game-assets-maker"
repo: "hyhy111/game-assets-maker"
license: "MIT"
stars: 153
language: "Python"
created: "2026-09-26"
updated: "2026-12-04"
forks: 20
open_issues: 0
commits_30d: 58
commit_cadence: "daily"
commits_90d: 100
size_kb: 6818
archived: false
flags: ["unverified"]
risk_notes: "unverified。記載された手順・機能の実用性と再現性は未確認。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120828953653072162"]
fetched_at: "2026-12-06T19:41:11.128668+00:00"
---

# Game Assets Maker

## 出来ること

- 公式READMEによると、動画から透明PNGアニメーションフレームを作成し、背景除去、後処理、フレーム整列、共通サイズまたはフレームごとのタイトなトリミングを行えます。タイトなトリミングではオフセットJSONを保存すると説明されています。

## 目的・背景

- READMEは、インディーゲーム開発者向けのデスクトップツールとして紹介しています。既存動画からフレームを作るほか、任意でAI画像・動画生成を利用できます。

## 依存関係

- 通常の利用ではPython、Node.js、ソースコードの取得は不要とREADMEに記載されています。背景除去では初回に選択したモデルの重みをダウンロードします。WindowsのWebView2が不足している場合は、案内に従ったオンラインインストールが必要です。

## 実行条件

- README記載のインストーラー対象はWindows x64とmacOS Apple Silicon（ARM64）です。Intel MacとLinuxのインストーラーは提供されていないと記載されています。モデルの準備後はローカル処理をオフラインで行えると説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GAMでアニメーションプロジェクトを作成し、動画を読み込みます。背景は単色を主とし、主体と背景の色が明確に異なる素材を使うようREADMEは案内しています。2. フレームの開始・終了位置と抽出間隔を選び、抽出します。3. 背景除去モデルを選択し、必要な重みを準備して背景を除去します。4. 必要に応じて穴埋め、エッジ縮小、フレーム整列を行います。5. 共通サイズまたはフレームごとのタイトなトリミングを選び、PNGフレームと関連JSONを出力します。タイトなトリミングでは再生時にオフセットを保持するようREADMEに記載されています。

## 変更履歴

- 2026-12-06: 初回登録
