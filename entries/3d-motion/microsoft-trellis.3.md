---
name: "TRELLIS.3"
genre: "3d-motion"
url: "https://github.com/microsoft/TRELLIS.3"
repo: "microsoft/TRELLIS.3"
license: "MIT"
stars: 300
language: "Python"
created: "2026-11-24"
updated: "2026-12-31"
forks: 8
open_issues: 5
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 634095
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は部分編集を主な公開機能として説明するが、公式READMEは現行リポジトリの提供物をshape generation inference codeのみとしている。最大2048³生成、最大8枚の参照画像、3D VAE不要についてはREADMEと一致。 READMEでは推論コードが提供するのはshape generationのみとされ、部分編集は現行リポジトリの提供機能として確認できない。学習コードと事前学習済み重みは未公開で、利用には別途チェックポイントが必要。Auxiliary modelには別ライセンスが適用され、RMBGの公開重みは非商用条件。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/mapte_fireball/status/2138787971595943973"]
fetched_at: "2027-01-01T07:40:56.114020+00:00"
---

# TRELLIS.3

## 出来ること

- 公式READMEによると、画像最大8枚と任意のテキスト指示から3D形状を生成し、テキストのみ・画像のみの入力にも対応する。解像度は512³、1024³、2048³を選択できる。単一モデルが3D形状を直接生成し、3D VAEを必要としないとREADMEは説明している。README冒頭の部分編集・領域更新の説明は技術レポートのワークフロー例であり、現行リポジトリが提供する推論コードはshape generationのみ。

## 目的・背景

- TRELLIS.3は、形状生成、表面の詳細化、選択領域の更新などの幾何操作を推論時に組み合わせる統合3D生成モデルとして紹介されている。READMEでは、リポジトリの現行提供範囲を形状生成の推論コードとしている。

## 依存関係

- README記載の前提はLinux、Python 3.12、BF16対応NVIDIA GPU、CUDA対応PyTorch・torchvisionと整合するCUDA Toolkit、C++コンパイラ、CPUレンダリング用Mesa EGL。補助モデルとしてQwen3-VL、DINOv3、RMBG-2.0を使用し、初回利用時に別途取得するかローカルで指定する。DINOv3とRMBG-2.0はアクセス申請が必要と記載。

## 実行条件

- Ubuntu例では依存パッケージ導入後、requirements.txtとCuMesh拡張をインストールする。事前学習済み重みは承認待ちで未公開。実行例には別途用意したチェックポイントディレクトリと完全な推論設定が必要で、configs/shape.json単体はチェックポイントではない。READMEは補助モデルをローカル実行し画像APIを使わないと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例ではTRELLIS3_CHECKPOINTにチェックポイントのパスを設定し、Trellis3ShapeToolkit.from_checkpoint(..., device="cuda:0")でパイプラインを読み込む。generateに画像パス列、任意のprompt、resolution、seed、output_dirを指定し、extract_meshでメッシュを取り出す。テキストのみでは画像リストを省き、画像のみではpromptを省く。Webデモはpython app.py --checkpoint "$TRELLIS3_CHECKPOINT"で起動する。

## 変更履歴

- 2027-01-01: 初回登録
