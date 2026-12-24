---
name: "ComfyUI-H3Image-SmallRefs"
genre: "image-gen"
url: "https://github.com/sepiablue-ai/ComfyUI-H3Image-SmallRefs"
repo: "sepiablue-ai/ComfyUI-H3Image-SmallRefs"
flags: ["unverified"]
risk_notes: "速度と出力品質の比較はREADME記載の作者による各条件1回の計測・確認で、独立検証は未実施。ref_long_edgeは512 pxのみ確認済み。作者はComfyUI内部のminimax_refs形式に依存し、ComfyUI側の仕様変更で動作しなくなる可能性を記載。"
stars: 0
forks: 0
open_issues: 0
size_kb: 26
language: "Python"
created: "2026-11-17"
updated: "2026-11-17"
archived: false
license: "GPL-3.0"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/sep_is_heim/status/2123247596684898349"]
fetched_at: "2026-12-24T13:46:33.178354+00:00"
---

# ComfyUI-H3Image-SmallRefs

## 出来ること

- MiniMax-H3-Image用の非公式ComfyUIカスタムノード。1枚目の参照画像は標準ノードと同様に処理し、2枚目以降はref_long_edgeで指定した長辺サイズに縦横比を保って調整します。既定値は512 px。

## 目的・背景

- READMEによると、標準のMiniMax H3 Image Conditioningノードは参照画像をテキストエンコーダ用・VAE用に拡大することがあり、事前に縮小しても標準ノード内で拡大されるため処理時間の短縮につながらない場合があります。このノードは2枚目以降の参照画像サイズを指定できるようにします。作者は速度比較と、細部の出力が変わる場合があることを報告しています。

## 依存関係

- READMEには追加の依存パッケージはないと記載されています。ComfyUIとMiniMax-H3-Image用のテキストエンコーダ、VAE等が必要です。

## 実行条件

- 作者の動作確認環境はComfyUI 0.45.0、RTX 4070 12GB。作者はComfyUI内部のminimax_refs形式に依存すると記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesでgit clone https://github.com/sepiablue-ai/ComfyUI-H3Image-SmallRefs を実行し、ComfyUIを再起動してブラウザを再読み込みします。標準のMiniMax H3 Image Conditioningの代わりにH3 Image Conditioning (small refs)を使い、clip、vae、prompt、width/height、ref_long_edge、imagesを接続します。READMEには画面用とAPI用の4枚参照サンプルワークフローも記載されています。

## 変更履歴

- 2026-12-24: 初回登録
