---
name: "WePocketModel 1.0 4B"
genre: "rag"
url: "https://huggingface.co/tencent/WePocketModel1.0-4B"
model: "tencent/WePocketModel1.0-4B"
license: "apache-2.0"
downloads: 4534
likes: 17
created: "2026-11-17"
updated: "2026-11-23"
flags: ["unverified"]
risk_notes: "投稿にあるQ4_K_Mの容量は別のWePocketModel1.0-4B-GGUF配布ページの情報。この登録対象は4B Safetensors版で、公式資料ではCPU実行時にFP32、重み約17 GiB、システムメモリ24 GiB以上を推奨。投稿中の2B GGUF容量はこの対象ページでは確認していない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2124941049206354104"]
fetched_at: "2026-12-27T16:56:48Z"
---

# WePocketModel 1.0 4B

## 出来ること

- 公式モデルカードでは、テキスト・画像・両者を交互に含む入力からの文章生成（OCR、画像キャプション、視覚質問応答など）、画像とテキストのL2正規化埋め込みによる検索・候補順位付け、選択肢・順序スコア・二値判断を挙げている。4B版の埋め込み次元は2048で、64、128、256、512、1024、2048次元を選択できる。これらは提供元が説明する機能で、独立した性能検証結果ではない。

## 目的・背景

- Tencent WeChat AIが、端末上のアプリ向けに開発した視覚言語モデル。提供元は、検索・生成・判断を共通のモデルで扱う用途を説明し、ゲーム画面とUIテキストの理解、ローカル情報検索、提案生成や選択肢判断を組み合わせた例を掲載している。

## 収録ファイル

- 対象ページは4B Transformers用Safetensorsチェックポイント。モデル本体の分割重みとインデックス、補助重み unimodel_aux.safetensors、設定・tokenizer・processor・chat template・runtime_sources・チェックサム情報などを含む。補助重みは本体の分割重みと一緒に置くよう公式READMEが案内している。

## 実行条件

- 公式READMEの環境例はPython 3.10〜3.13、PyTorch 2.10.0、torchvision 0.25.0。CUDA 12.8のGPU例とCPU用PyTorchの手順がある。対象のSafetensors版はCPUでFP32実行し、公式推奨はシステムメモリ24 GiB以上。GGUF版は別の配布リポジトリで、Q4_K_Mの容量を本対象のSafetensors重み容量として扱わない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Tencent公式のWePocketModelリポジトリを取得し、Python仮想環境で対象デバイス向けPyTorchと inference/requirements.txt を導入する。CPUでは examples/cpu/ 配下の各タスク用スクリプトを使う。公式モデルカードにはCPU生成例として bash examples/cpu/generation/run.sh single_text、埋め込み例として inference/infer_cpu.py と --embedding-dim の指定がある。モデルカードは初回実行時にHubキャッシュへチェックポイントを取得すると説明している。

## 変更履歴

- 2026-12-27: 初回登録
