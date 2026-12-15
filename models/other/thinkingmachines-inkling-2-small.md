---
name: "Inkling 2 Small (NVFP4)"
genre: "other"
url: "https://huggingface.co/thinkingmachines/Inkling-2-Small"
model: "thinkingmachines/Inkling-2-Small"
license: "apache-2.0"
downloads: 240551
likes: 746
created: "2026-11-04"
updated: "2026-11-20"
flags: ["unverified"]
risk_notes: "モデルカードはNVFP4版の実行に合計500GB以上のGPU VRAMを要すると記載しています。Transformers公式ドキュメントでは現時点でMXFP8版のみ対応とされているため、実行環境を選ぶ際は各フレームワークの対応状況を確認してください。実機での動作は未検証です。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NVIDIAAI/status/2121382667015090517"]
fetched_at: "2026-12-15T07:04:23Z"
---

# Inkling 2 Small (NVFP4)

## 出来ること

- 公式モデルカードによると、テキストと画像を入力し、テキストを出力するマルチモーダルモデルです。会話、指示追従、コーディング支援、エージェントやRAGを含むアプリケーション向けとして紹介されています。これらは配布者による説明です。

## 目的・背景

- Thinking Machines Labは、研究、ファインチューニング、下流製品への統合向けにオープンウェイトとして公開したと説明しています。

## 収録ファイル

- 公式配布ページにはNVFP4版とMXFP8版のチェックポイント形式が記載されています。この対象リポジトリはNVFP4を含む `thinkingmachines/Inkling-2-Small` です。

## 実行条件

- モデルカードの記載では、NVFP4版は合計500GB以上のGPU VRAMを備えるGPUクラスタが必要で、例としてNVIDIA B300 2基またはH200 4基を挙げています。実行にはSGLang、vLLM、TokenSpeed、Unsloth、またはHugging Faceなどの推論デプロイ用フレームワークと各依存ライブラリが必要です。Transformers公式ドキュメントは現時点でMXFP8版のみ対応と記載しています。

対応言語: モデルカードは英語および他言語での利用を意図し、一般的な多言語能力があると説明している。具体的な言語の網羅リストは確認できない。（出典: https://huggingface.co/thinkingmachines/Inkling-2-Small）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式モデルカードはローカル推論用の選択肢としてSGLang、vLLM、TokenSpeed、Unslothを挙げ、それぞれのレシピへ案内しています。利用時は対象チェックポイントとフレームワークの対応、および必要な依存ライブラリを各レシピで確認してください。

## 変更履歴

- 2026-12-15: 初回登録
