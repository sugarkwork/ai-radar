---
name: "RefineICL-2"
genre: "eval"
url: "https://huggingface.co/inclusionAI/LingSante-Pulse-RefineICL-2"
model: "inclusionAI/LingSante-Pulse-RefineICL-2"
license: "other"
flags: ["unverified"]
risk_notes: "モデルカードは対象コード・重み等のライセンスをMITNC-1.0と記載。投稿にある参照先の現行LICENSEはMITNC-1.1で、対象モデルのライセンス本文ではない。対象モデルの適用条件はモデルカード内のLICENSEで確認すること。ベンチマーク値は作者側の評価報告であり、独立実測ではない。"
downloads: 0
likes: 27
created: "2026-12-22"
updated: "2026-12-22"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/NFT_Chen/status/2136965128851689872"]
fetched_at: "2026-12-27T14:46:49.347904+00:00"
---

# RefineICL-2

## 出来ること

- 表形式のラベル付きデータから、分類のクラス確率または回帰の連続値を予測するモデルとして公開されている。モデルカードには、凍結チェックポイントを使うNative Modelと、学習データ上で特徴調整・探索を行うThinking Systemの説明がある。性能値は作者側の評価報告。

## 目的・背景

- RefineICL-2の分類・回帰チェックポイントと推論コード、ベンチマーク手順を公開するモデルページ。LingSante-Pulseとの連携例にも触れているが、両モデルの重みは別と説明されている。

## 収録ファイル

- 分類・回帰用のFP32 safetensorsチェックポイント（モデルカード記載のパラメータ数はそれぞれ163,344,602、165,359,543）、設定ファイル、推論コードおよびベンチマーク関連資料。モデルカードはPythonパッケージにコードのみを含む場合があると説明している。

## 実行条件

- 単体推論はPython 3.12を案内。モデルカードのベンチマーク手順はLinux、Python 3.12、uv、CUDA 12.8対応ドライバー、公式データへのアクセスを条件としている。例ではCUDA利用可能時はCUDA、そうでなければCPUを使う。実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのQuick startでは、リポジトリのルートで仮想環境を作り、requirements.txtとパッケージをインストールした後、RefineICLClassifierまたはRefineICLRegressorでfitし、predict_probaまたはpredictを呼び出す例を掲載。入力はpandas DataFrameまたは2次元数値配列で、学習時と予測時に列と順序を揃え、文字列や時刻は事前に符号化する。

## 変更履歴

- 2026-12-27: 初回登録
