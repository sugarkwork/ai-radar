---
name: "MiniMax-H3-Image-PE"
genre: "image-gen"
url: "https://huggingface.co/MiniMaxAI/MiniMax-H3-Image-PE"
model: "MiniMaxAI/MiniMax-H3-Image-PE"
license: "other"
flags: ["unverified"]
risk_notes: "投稿は画像編集も公開モデルの機能として紹介しているが、公式READMEでは編集PEは開発中で、当該ワークフローにはプロンプトのみを提供すると明記されている。他の画像生成モデルへの汎用的な適合性や画質改善の程度は確認できない。"
downloads: 5394
likes: 105
created: "2026-11-08"
updated: "2026-11-10"
type: "model"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/lujunneng/status/2120904964365226435"]
fetched_at: "2026-12-21T00:26:00Z"
---

# MiniMax-H3-Image-PE

## 出来ること

- 短い文章から画像の詳細な描写と推奨アスペクト比を生成する。SGLangの例では expanded_caption と aspect_ratio をJSONで受け取る。画像編集については、参照画像の順序と比率を含めて視覚言語モデルに渡すプロンプト例がある。編集PEは開発中。

## 目的・背景

- MiniMax-H3-Image向けに画像生成前の指示を具体化する。公開カードによればQwen3.8-27Bを微調整したFP4モデル。画像自体は別の生成モデルで作る。

## 収録ファイル

- モデル重み、prompt/t2i/task_prompt.txt、system_prompt.txt、request_params.json、scripts/expand_prompt.py、編集用の prompt/edit/task_prompt.txt が公式READMEで案内されている。

## 実行条件

- 公式のSGLang例は sglang>=0.5.23 と xgrammar>=0.2.7 を推奨。Diffusers経由の例はPyTorch、Transformers、XGrammar等を使用し、CUDA上で重みに約19 GiBのGPUメモリを使用すると説明されている。GPUのFP4対応状況によりbitsandbytesを利用する。対応OSの明記は確認できない。利用条件はMiniMax独自のCommunity Licenseを参照。

対応言語: モデルカードの言語指定は英語。編集プロンプトの説明文も英語で、引用対象の文字列は指定言語を保持すると説明されている。（出典: https://huggingface.co/MiniMaxAI/MiniMax-H3-Image-PE/raw/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式リポジトリのローカルコピーを基準に、README記載の sglang serve コマンドでモデルを起動する。続いて python3 scripts/expand_prompt.py --url http://0.0.0.0:30000 --model MiniMax-H3-Image-PE "An orange tabby cat sleeping on a sunlit windowsill." を実行する。自動比率を選択した場合は返された aspect_ratio を画像生成に使用する。明示した比率を選んだ場合はその値を使用する。

## 変更履歴

- 2026-12-21: 初回登録
