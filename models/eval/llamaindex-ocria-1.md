---
name: "OCRia-1"
genre: "eval"
url: "https://huggingface.co/llamaindex/OCRia-1"
model: "llamaindex/OCRia-1"
license: "other"
flags: ["unverified"]
risk_notes: "ParseBench等の順位・スコアおよび推論速度は配布者の記載で、独立実測ではありません。投稿にある「ParseBench 1で84.65、ParseBench 2で85.24」は公式ページの数値表記（ParseBench 1で84.7、ParseBench 2で85.2）と丸め方が異なります。商用利用は年間売上・資金調達額の閾値や競合サービスへの利用条件により追加ライセンスが必要な場合があります。"
downloads: 266135
likes: 152
created: "2026-11-13"
updated: "2026-11-25"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/OLDPANN/status/2125494738086453733"]
fetched_at: "2026-12-28T17:45:17Z"
---

# OCRia-1

## 出来ること

- 文書ページの画像を入力し、ページ内容をMarkdownとして出力する。表はHTML形式で、複雑な表、グラフのデータ、数式、手書き文字、複数段組などを扱うことを想定している。モデル単体の処理はページ画像からの認識で、レイアウト検出器や従来型OCR、PDFテキスト層を前提としない。機能・ベンチマーク性能の説明は配布者によるもの。

## 目的・背景

- LlamaIndexは、文書解析VLMで難しいとする結合セルや複雑な表、グラフ、書式・レイアウトを扱うためのモデルとして公開している。モデルカードによるとQwen3.5-4Bを基に、約10万ページでSFTとGRPOを実施した。

## 収録ファイル

- BF16重み（model.safetensors、約10.35 GB）、prompt.txt、モデル設定・tokenizer関連ファイル、レイアウト位置情報を追加するocria_grounding/コード、examples/等。配布ページは、重みとocria_grounding/コードにOCRia-1 Model and Code Licenseを適用すると記載。

## 実行条件

- GPUサーバーではvLLM 0.30以降を使用し、起動時のカーネルコンパイルにCUDA Toolkit（nvcc）が必要。ページカード記載の例ではモデル長32768、画像1枚まで。Linux・Windows・macOSでのllama.cpp/Ollama利用は別の公式GGUFリポジトリを案内している。モデルカードはBF16重みを未最適化版とし、NVFP4/FP8量子化・投機デコード・カスタムカーネルを使うLlamaParse本番スタックの速度とは区別している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式Quickstartでは `vllm serve llamaindex/OCRia-1 --served-model-name ocria-1 --max-model-len 32768 --limit-mm-per-prompt '{"image": 1}'` でサーバーを起動する。各ページを1枚の画像として送り、prompt.txtをsystemメッセージに設定する。thinkingを無効にする必要があると説明されている。

## 変更履歴

- 2026-12-28: 初回登録
