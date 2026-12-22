---
name: "Unlimited SVG Works"
genre: "image-gen"
url: "https://github.com/baidu/Unlimited-SVG"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: X投稿はUnlimited-SVGをCPUで実行できたと述べるが、公式READMEは互換性のあるNVIDIAドライバーと空きのあるBF16対応GPUを実行条件として記載している。投稿者のCPU実行条件は確認できず、READMEの条件とは食い違う。 投稿者はCPUで実行できたと述べていますが、公式READMEは互換性のあるNVIDIAドライバーと空きのあるBF16対応GPUを実行条件として記載しています。投稿の実行環境やCPU実行の条件は確認できていません。"
repo: "baidu/Unlimited-SVG"
stars: 5933
forks: 489
open_issues: 33
size_kb: 10356
language: "Python"
created: "2026-11-25"
updated: "2026-12-16"
archived: false
license: "MIT"
commits_30d: 15
commits_90d: 15
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134239872349294673"]
fetched_at: "2026-12-21T23:13:21.730944+00:00"
---

# Unlimited SVG Works

## 出来ること

- 公式READMEによると、画像を構造化され編集可能なSVGへ変換するマルチモーダルモデルです。README掲載のベンチマークではUnlimited SVGの総合スコアは68.6/100と記載されています。これはREADMEが報告する評価結果で、個別画像での品質や投稿例の再現を示すものではありません。

## 目的・背景

- READMEは、複雑な画像のSVG生成では出力が10,000トークンを超えることがあり、長い生成がボトルネックになると説明しています。画像側ではDeepEncoderによる2048×2048画像の1024視覚トークンへの圧縮、デコード側ではMoE構成によるトークン当たり約0.5Bパラメータの活性化を採用すると説明しています。これらはREADMEに記載された設計説明です。

## 依存関係

- READMEのTransformers例では、Python 3.12の仮想環境を作り、torch 2.6.0、torchvision 0.21.0、transformers 4.46.3など指定バージョンの依存パッケージをuvでインストールします。モデルはHugging Faceのbaidu/Unlimited-SVGを使用します。

## 実行条件

- 公式READMEはx86-64 Linux、uv、互換性のあるNVIDIAドライバー、空きのあるBF16対応GPUを条件として記載しています。画像はアスペクト比を保って長辺2048ピクセルに縮小し、灰色の2048×2048キャンバス中央へ配置する手順です。透明部分は先に白へ合成するとしています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのルートでREADMEの依存関係をuvでインストールし、掲載コードをinfer_hf.pyとして保存します。画像パスを引数に指定して実行する手順ですが、提供されたREADME本文はコード途中で終わっているため、保存するコード全体と最終的な起動コマンドはここでは確認できません。

## 変更履歴

- 2026-12-22: 初回登録
