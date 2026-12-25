---
name: "Dreamlet 1.0"
genre: "image-gen"
url: "https://huggingface.co/butterfly-ai-labs/Dreamlet-1.0"
flags: ["unverified"]
risk_notes: "生成品質の比較は作者の評価。モデルカードによると、人体、細かな顔、細部、文字描画はシードによって不安定。学習用の第三者データと外部モデルにはそれぞれの利用条件が適用される。"
model: "butterfly-ai-labs/Dreamlet-1.0"
downloads: 0
likes: 4
created: "2026-12-11"
updated: "2026-12-16"
license: "apache-2.0"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ai_hakase_/status/2133383192291750312"]
fetched_at: "2026-12-25T07:43:12Z"
---

# Dreamlet 1.0

## 出来ること

- ButterFly AI Labsによる実験的な約150Mパラメータのテキスト画像生成モデル。DiT-B/2とFlow Matchingを採用し、Flan-T5-baseでテキストを条件付け、SD 1.5のVAEで画像を復号する。配布コードには256×256・512×512の生成設定とGradio UIがある。

## 目的・背景

- 作者によれば、COCO 2017の10万画像で512×512の事前学習を行い、約21.5万画像の混合データで256×256の継続学習とBLIP-Largeによる再キャプションを実施。その後512×512に戻して微調整した。作者は生成結果の一貫性を理由に256版を推奨している。

## 収録ファイル

- finetuned_model_256.pt は step、model、model_ema を収録。finetuned_model_512.pt はさらに optimizer、scheduler を収録。pretrained_model_512.pt は step、model、model_ema、optimizer を収録する。モデルカードによれば各重み辞書には203テンソルがある。model.py、inference.py、requirements.txt、run_windows.bat、作例も公開されている。

## 実行条件

- 配布元の手順はWindowsとPython 3.11を対象とする。requirements.txtにはCUDA 12.6向けPyTorch、torchvision、diffusers、transformers、Pillow、sentencepiece、Gradioを指定。推論コードはCUDAが利用可能ならCUDA、なければCPUを選ぶ。初回の外部モデル取得にはネット接続が必要。配布物はApache 2.0と表示されている。第三者データと外部モデルの条件は別途確認が必要。

対応言語: 画像生成のプロンプトには英語を推奨。20〜40語の自然な描写が推奨条件。日本語入力の対応状況は不明。（出典: https://huggingface.co/butterfly-ai-labs/Dreamlet-1.0）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 推奨のfinetuned_model_256.ptとmodel.py、inference.py、requirements.txt、run_windows.batを同じフォルダに置き、バッチファイルを起動する。仮想環境の作成と依存関係の導入後、Gradio UIが開く。重みは既定のmodel_emaを選択できる。作者の推奨設定は35ステップ、CFG 3.5、CFG Rescale 0.7、Time Shift 1.75。英語の20〜40語の描写を推奨し、複数シードでの試行を案内している。

## 変更履歴

- 2026-12-25: 初回登録
