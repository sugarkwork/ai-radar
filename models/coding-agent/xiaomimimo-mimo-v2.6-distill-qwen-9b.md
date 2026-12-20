---
name: "Xiaomi MiMo-V2.6-Distill-Qwen-9B"
genre: "coding-agent"
url: "https://huggingface.co/XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B"
model: "XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B"
license: "mit"
flags: ["unverified"]
risk_notes: "公式モデルカードには必要なGPUメモリなどの最低ハードウェア要件と、利用者が入力・出力に使える自然言語の対応範囲が明記されていない。実用性・再現性は未確認。"
downloads: 23537
likes: 722
created: "2026-09-21"
updated: "2026-11-27"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ai_hakase_/status/2122118210568773861"]
fetched_at: "2026-12-20T03:26:57.429137+00:00"
---

# Xiaomi MiMo-V2.6-Distill-Qwen-9B

## 出来ること

- 公式モデルカードでは、コーディング、汎用エージェントタスク、ビジュアルコーディング、サイバーセキュリティを扱う9Bモデルと説明されている。これは配布者による説明。カード掲載の評価値も配布者が技術報告書に基づいて示したもので、独立実測として確認したものではない。

## 目的・背景

- Xiaomi MiMoがQwen3.5-9BをMiMo生成データで教師ありファインチューニングしたモデル。配布者は、エージェント強化学習の研究を始めるためのSFTチェックポイントとして公開したと説明している。

## 収録ファイル

- Hugging FaceのモデルページではSafetensors形式、9Bパラメータ、BF16と表示されている。ページにはトークナイザーとMiMo v2.6のチャットテンプレートを含むとの記載がある。

## 実行条件

- 公式モデルカードのクイックスタートは、Qwen3.5対応の新しいSGLangビルドを使用し、モデルIDを指定してサーバーを起動する手順を示す。GPUメモリ等の最低要件はカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード記載の例では、`sglang serve --model-path XiaomiMiMo/MiMo-V2.6-Distill-Qwen-9B --reasoning-parser mimo --host 0.0.0.0 --port 30000` で起動し、OpenAI Pythonクライアントから `http://localhost:30000/v1` に問い合わせる。thinkingを使う例では `extra_body={"chat_template_kwargs": {"enable_thinking": True}}` を指定する。実行・再現性は未確認。

## 変更履歴

- 2026-12-20: 初回登録
