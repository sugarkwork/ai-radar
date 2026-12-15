---
name: "Panda-1"
genre: "other"
url: "https://huggingface.co/aicodeking2/panda-1"
model: "aicodeking2/panda-1"
license: "other"
downloads: 210
likes: 28
created: "2026-12-09"
updated: "2026-12-11"
flags: ["unverified"]
risk_notes: "人間らしい文章の評価値は作者による小規模なPangram検出器テスト（thinking OFF n=41、ON n=24）であり、別検出器や実利用で同じ結果になることは保証されない。利用時はPanda-1の表示と指定リンク、およびベースモデルのライセンス条件が必要。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/aicodeking/status/2131953018643890241"]
fetched_at: "2026-12-15T06:55:47.174692+00:00"
---

# Panda-1

## 出来ること

- Qwen4-35B-A3BをベースにしたLoRAアダプターで、フォーラムや手紙のような文体で文章を生成する。モデルカードにはvLLMサーバー経由とTransformers + PEFTでの利用例がある。作者のPangramテスト結果はモデルカードに記載されているが、小規模な評価であり、汎用的な人間判定性能を示すものではない。

## 目的・背景

- 作者は、洗練されたアシスタント調よりも、人がフォーラムや手紙で書くような口調を目指したと説明している。作者報告では、指示追従スコアはthinking OFFで0.75、ONで0.64。形式・長さの指定を外すことがあり、事実誤りや個人的な経験を捏造する場合があるため、重要な情報は確認が必要。モデルカードは英語のみとしている。

## 収録ファイル

- LoRAアダプター。モデル 카드ではQwen/Qwen4-35B-A3B向けのPanda-2.3 writer、round-1 SMPOのcheckpoint-100と説明されている。

## 実行条件

- ベースモデルQwen/Qwen4-35B-A3BとLoRA対応の実行環境が必要。モデルカードにはvLLMおよびTransformers、PEFTを使う例がある。ベースモデルはMoE、総パラメーター35B／active 3Bと記載。必要メモリーなどの具体的なハードウェア要件はモデルカードで確認できない。

対応言語: 英語。モデルカードでは英語のみと説明。（出典: https://huggingface.co/aicodeking2/panda-1）
日本語対応: 日本語対応はモデルカードに記載なし。作者は英語のみと説明しているため、日本語対応は確認できない。（出典: https://huggingface.co/aicodeking2/panda-1）

## 使い方

- モデルカード掲載のPEFT例では、AutoModelForCausalLM.from_pretrained("Qwen/Qwen4-35B-A3B")でベースモデルを読み、PeftModel.from_pretrained(base_model, "aicodeking2/panda-1")でアダプターを適用する。vLLM例では--enable-lora、--max-lora-rank 64、--lora-modules panda-1=aicodeking2/panda-1を指定してサーバーを起動する。thinkingは既定でOFF、ONにする場合はreasoning_effort="high"を指定する。公開利用時にはPanda-1の名称とモデルカード、bambooed.ai/writeへのリンクを表示し、Qwenベースモデルのライセンスにも従う。

## 変更履歴

- 2026-12-15: 初回登録
