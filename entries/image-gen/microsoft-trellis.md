---
name: "TRELLIS"
genre: "image-gen"
url: "https://github.com/microsoft/TRELLIS"
repo: "microsoft/TRELLIS"
flags: ["unverified"]
risk_notes: "利用者が入力・出力に使える自然言語、とくに日本語への対応はREADMEから確認できません。"
stars: 14420
forks: 1439
open_issues: 265
size_kb: 1125580
language: "Python"
created: "2024-12-02"
updated: "2026-10-27"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/dextune/status/2120063927589474376"]
fetched_at: "2026-11-27T22:14:55.087581+00:00"
---

# TRELLIS

## 出来ること

- テキストまたは画像のプロンプトから3Dアセットを生成し、Radiance Fields、3D Gaussians、メッシュなどの形式に出力できます。生成したアセットのバリエーション作成や局所編集にも対応するとREADMEは説明しています。

## 目的・背景

- READMEによると、統一されたStructured LATent（SLAT）表現から複数の出力形式へデコードする3Dアセット生成モデルです。事前学習済みモデルを公開しています。品質や既存手法との比較に関する記述はREADME上の開発者の説明です。

## 依存関係

- README記載の導入手順では、依存関係の管理にCondaを推奨し、サブモジュールのコンパイルにCUDA Toolkitが必要です。基本構成ではPyTorch、xformers、flash-attnなどを導入するコマンド例があります。

## 実行条件

- READMEではLinuxのみでテスト済みとし、NVIDIA GPUのメモリ16GB以上を必要条件として記載しています。Python 3.8以上が必要です。CUDA 11.8および12.2でテストしたと記載されています。Windowsは未十分検証とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを`git clone --recurse-submodules https://github.com/microsoft/TRELLIS.git`で取得し、READMEの例に従って`. ./setup.sh --new-env --basic --xformers --flash-attn --diffoctreerast --spconv --mipgaussian --kaolin --nvdiffrast`を実行します。最小利用例は`example.py`にあり、事前学習済みモデルは`TrellisImageTo3DPipeline.from_pretrained("microsoft/TRELLIS-image-large")`のように読み込めます。

## 変更履歴

- 2026-12-04: 初回登録
