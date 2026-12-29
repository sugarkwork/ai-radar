---
name: "UniTEX"
genre: "3d-motion"
url: "https://github.com/YixunLiang/UniTEX"
flags: ["unverified"]
risk_notes: "対応OS、必要なGPU・VRAM、入力メッシュと出力テクスチャの対応形式、取得される各チェックポイントの利用条件は添付READMEから確認できない。リポジトリのライセンスをチェックポイントにも適用できるかは不明。"
repo: "YixunLiang/UniTEX"
stars: 219
forks: 10
open_issues: 0
size_kb: 66204
language: "Python"
created: "2025-05-29"
updated: "2026-03-19"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/cutetoxicguy/status/2137843573559042502"]
fetched_at: "2026-12-29T17:16:41.934715+00:00"
---

# UniTEX

## 出来ること

- 参照画像と既存の3Dメッシュからテクスチャを生成する2段階のフレームワーク。READMEによると、多視点画像を生成し、画像と形状から3D空間上の連続的なテクスチャ関数を予測する。著者はメッシュのトポロジーに依存しない表現だと説明している。実機での品質は未検証。

## 目的・背景

- 多視点画像を3D形状に再投影した後、UVベースのインペインティングで補完する際のトポロジー上の曖昧さに対処するため、3D空間でテクスチャ関数を扱う手法として提案されている。

## 依存関係

- READMEの導入例はPython 3.10、CUDA Toolkit 11.8、PyTorch 2.4.1、Kaolin、requirements.txtの依存パッケージ、nvdiffrastを指定している。超解像を使う場合は別途TSD_SRのチェックポイントなどを準備する。slangtorchでエラーが生じる場合のバージョン変更案も記載されている。

## 実行条件

- READMEの例では参照画像と入力メッシュのパス、出力先を指定する。チェックポイントはコードが自動取得すると記載されている。対応OSやGPU・VRAMの要件、ファイル形式はREADMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従って環境を準備し、付属例をpython run.pyで実行する。独自入力ではCustomRGBTextureFullPipelineを初期化し、出力先、参照画像、メッシュの各パスを渡す。超解像を有効にする場合は追加チェックポイントとパスの設定が必要。

## 変更履歴

- 2026-12-29: 初回登録
