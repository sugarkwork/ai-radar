---
name: "GigaChat 4 708B-A41B"
genre: "other"
url: "https://huggingface.co/ai-sage/GigaChat4-708B-A41B"
model: "ai-sage/GigaChat4-708B-A41B"
license: "mit"
downloads: 3512
likes: 212
created: "2026-11-20"
updated: "2026-12-01"
flags: ["unverified"]
risk_notes: "投稿は「SberがHugging Faceに公開」と述べているが、対象リポジトリの所有者はai-sageで、確認した公式ブログから対象リポジトリへの直接の配布主体関係は確認できなかった。モデルカードでは708B総パラメータ、41B active/token、最大1,048,576トークンを確認。実行例は2ノード各8基のH100 80GB構成であり、一般的な環境での実行可能性や実機性能は未確認。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/upeshinmars/status/2126156702038843445"]
fetched_at: "2027-01-01T01:02:24.325730+00:00"
---

# GigaChat 4 708B-A41B

## 出来ること

- モデルカードは、長文書の質問応答、コーディング、数学的推論、構造化出力、ツール呼び出し、複数段階のエージェントタスクをサポートすると説明している。instant / reasoningモードは同一チェックポイントで選択できる。これらはモデル提供者の記載で、独立した性能検証ではない。

## 目的・背景

- Sberの公式記事によれば、GigaChat 4は37Bと708Bのモデル系列で、最大100万トークンの文脈を扱う設計。708B版ではGated DeltaNetの線形注意層とDeepSeek Sparse Attentionを組み合わせ、長い文脈での処理を目的としている。

## 収録ファイル

- 対象Hugging FaceリポジトリはFP8のinstruction-tunedモデル。公式記事・モデルカードは、別リポジトリとしてGGUF版、BF16 instruction-tuned版、BF16 base版、中間チェックポイントも挙げている。

## 実行条件

- モデルカードの例はSGLangまたはvLLMを使い、2ノードに各8基のH100 80GB GPUを配置する構成。vLLM例はGigaChat 4対応コミットを指定している。必要な依存関係や設定はモデルカードの該当手順を参照。ほかの構成での実行可否はここでは確認していない。

対応言語: モデルカードはRussianとEnglishのタグを付け、multilingual conversationをサポートすると記載している。具体的な対応言語一覧は確認できず。（出典: https://huggingface.co/ai-sage/GigaChat4-708B-A41B）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードにはSGLangおよびvLLMでのサービング手順と、OpenAI互換Chat Completions APIの例がある。reasoningモードはchat_template_kwargs.reasoning=true、instantモードはfalseに設定する。ツール呼び出しはAPIリクエストにツール定義を渡し、返された関数名と引数をアプリ側で実行する例が記載されている。

## 変更履歴

- 2027-01-01: 初回登録
