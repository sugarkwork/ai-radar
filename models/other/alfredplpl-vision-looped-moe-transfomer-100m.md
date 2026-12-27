---
name: "Vision Looped MoE Transformer 100M"
genre: "other"
url: "https://huggingface.co/alfredplpl/Vision-Looped-MoE-Transfomer-100M"
model: "alfredplpl/Vision-Looped-MoE-Transfomer-100M"
license: "mit"
downloads: 0
likes: 2
created: "2026-12-12"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "Top-1精度98.92%は作者がVisualAtomの分割検証セットで報告した値で、独立した評価結果ではありません。別データでの性能は確認できていません。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/alfredplpl/status/2131562750166110691"]
fetched_at: "2026-12-27T13:47:32.052050+00:00"
---

# Vision Looped MoE Transformer 100M

## 出来ること

- VisualAtomの1,000クラス向け画像分類を行い、入力画像に対する上位クラス名とsoftmax確率を出力します。モデルカード記載のCPU推論手順では、入力をRGBに変換し、必要に応じて512×512にリサイズします。

## 目的・背景

- 作者は、VisualAtomの1,000クラスを分類するVision Transformerとして説明しています。モデルカードによると、学習はクラスごとに約90%を訓練、約10%を検証に分け、30エポック実施したとのことです。

## 収録ファイル

- モデルカードはCPU推論用の `visualatom-inference.pt`（約399 MB）を案内しています。FP32のモデル重み、クラス名、モデル構成、ループ回数、エポック番号を含むと記載されています。モデル定義・学習コード・CPU推論コードは作者のGitHubリポジトリにあります。

## 実行条件

- READMEではPython 3.10以上、推論用のCPU版PyTorchを案内しています。学習にはCUDA対応版PyTorchとNVIDIAドライバーが必要とされています。READMEの依存関係は `requirements.txt` に記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の手順では、GitHubリポジトリを取得し、CPU版PyTorchと `requirements.txt`、`huggingface_hub` を導入します。次に `hf download alfredplpl/Vision-Looped-MoE-Transfomer-100M visualatom-inference.pt --type model --local-dir checkpoints/visualatom-100m-30ep` でチェックポイントを取得し、`python predict.py <画像パス> --checkpoint checkpoints/visualatom-100m-30ep/visualatom-inference.pt --threads 4 --top-k 5` で推論します。実行コマンドと前提条件はモデルカードおよび作者のREADMEに記載されています。

## 変更履歴

- 2026-12-27: 初回登録
