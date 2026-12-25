---
name: "Image-to-Pixel"
genre: "image-gen"
url: "https://github.com/Tezumie/Image-to-Pixel"
flags: ["unverified"]
risk_notes: "元投稿の建築空間レンダリング手順と、このリポジトリとの直接的な関係は確認できない。掲載内容はREADMEに記載された機能に限定する。"
repo: "Tezumie/Image-to-Pixel"
stars: 588
forks: 58
open_issues: 1
size_kb: 1581
language: "JavaScript"
created: "2023-07-31"
updated: "2026-11-11"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 11
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/BeyondTheBoxCN/status/2136100598919369176"]
fetched_at: "2026-12-25T00:55:38.132260+00:00"
---

# Image-to-Pixel

## 出来ること

- 画像や動画をピクセルアートに変換するブラウザーエディターとnpmパッケージ。16種類のディザリング、24種類の内蔵パレット、バッチ処理、動画書き出し、スプライトシートやタイルセットの出力を提供する。READMEではGIF、WebM、MP4、PNG連番への動画書き出しを説明している。

## 目的・背景

- 画像や動画を限られた色と解像度で表現し、ゲーム用の画像素材などを制作するためのツール。

## 依存関係

- READMEによるとGPU処理にはWebGL 2とShaderMateを使用する。WebGLがない環境向けのCPU処理経路もある。動画用のエントリーポイントはWebCodecsを使用する。

## 実行条件

- ブラウザー版は公式エディターから利用できる。ライブラリはnpmで導入可能。開発環境にはNode 22を指定している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式エディター https://tezumie.github.io/Image-to-Pixel/editor/ を開く。ライブラリとして使う場合は npm i image-to-pixel を実行し、createPixelator() で初期化する。process() に画像、サイズ、パレット、ディザリング設定を渡し、結果をCanvasまたはBlobに変換する。

## 変更履歴

- 2026-12-25: 初回登録
