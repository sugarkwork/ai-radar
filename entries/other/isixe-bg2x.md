---
name: "bg2x"
genre: "other"
url: "https://github.com/isixe/bg2x"
repo: "isixe/bg2x"
stars: 251
forks: 10
open_issues: 0
size_kb: 3921
language: "Vue"
created: "2026-09-27"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 46
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/fhwofjow51260/status/2120495060852920449"]
fetched_at: "2026-12-03T01:21:01.141913+00:00"
---

# bg2x

## 出来ること

- 作者の説明では、Real-ESRGAN、Swin2SR、Real-CUGANを使って画像を最大4倍に拡大でき、写真・アニメ・イラスト・圧縮画像向けの10モデルをオンデマンドで利用できます。入力画像はブラウザー内で処理し、出力はPNG、JPG、WebPに対応。複数画像の順次処理やZIP一括ダウンロードも記載されています。

## 目的・背景

- READMEは、バックエンドへの画像アップロードなしで使う、プライバシー重視の画像超解像ツールと説明しています。推論はONNX Runtime WebをWeb Worker内で実行し、WebGPUが利用可能なら使用、利用できない場合はWASMへフォールバックするとしています。これらの効果・動作は作者の説明に基づき、独立検証はしていません。

## 依存関係

- 開発にはpnpmを使用します。推論にはONNX Runtime Web（WASM / WebGPU）を使い、モデルはHugging Faceから必要に応じてダウンロードしてIndexedDBにキャッシュします。主配布元に接続できない場合はModelScopeミラーを使うとREADMEにあります。

## 実行条件

- 開発サーバーは `pnpm dev`、本番ビルドは `pnpm build`。デスクトップ版のビルドは `pnpm desktop:pack` です。READMEによると、WASMのマルチスレッド推論には本番ホストで `Cross-Origin-Opener-Policy: same-origin` と `Cross-Origin-Embedder-Policy: require-corp` が必要で、未設定時は単一スレッドにフォールバックします。デスクトップ版はWindows、macOS、Linux向けと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをクローンし、`pnpm install` の後に `pnpm dev` を実行します。READMEは `pnpm-lock.yaml` を唯一のロックファイルとしており、`npm install` を使わないよう案内しています。

## 変更履歴

- 2026-12-04: 初回登録
