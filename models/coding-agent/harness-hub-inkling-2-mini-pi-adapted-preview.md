---
name: "Inkling-2-Mini-pi-adapted-preview"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted-preview"
model: "harness-hub/Inkling-2-Mini-pi-adapted-preview"
license: "apache-2.0"
downloads: 242
likes: 39
created: "2026-11-27"
updated: "2026-11-27"
flags: ["unverified"]
risk_notes: "ベンチマークはTerminal-Bench 2.1の87タスクとSWE-bench Pro hardの51タスクで、カード記載の95%区間はそれぞれ約±8、±11ポイント。著者は精度差をノイズの範囲としている。日本語対応の明示は確認できず、対応言語は不明。実行環境の最小ハードウェア要件も記載なし。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2126632846349480037"]
fetched_at: "2027-01-02T12:14:50.026443+00:00"
---

# Inkling-2-Mini-pi-adapted-preview

## 出来ること

- Inkling-2-Miniをpi coding agentのバックエンドとして使うためのLoRAアダプター。モデルカード掲載の比較では、reasoning effort noneの条件でベースモデルと同じく解けたタスクについて、tool callsがTerminal-Bench 2.1で27%、SWE-bench Proで39%少なかったと作者が報告している。

## 目的・背景

- TRLの強化学習で、pi coding agentのreasoning effort none向けに調整したプレビューアダプター。カードによると、1,050件のHarborタスクを使い、AsyncGRPOとLoRAで200ステップ学習した。

## 収録ファイル

- Safetensors形式のLoRAアダプター。モデルカードのFiles欄にはadapter_config.json、adapter_model.safetensors、README.md、vllm/ディレクトリ等が掲載されている。

## 実行条件

- ベースモデルthinkingmachines/Inkling-2-Miniが必要。モデルカードではvLLM nightlyを使い、reasoning_effortをnoneに設定する手順を案内している。piから利用する場合はopenai-completions API設定が必要で、Responses API向けには学習されていない。llama.cpp向けには別のGGUFアダプターが案内されている。カードは最小ハードウェア要件を示していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- PEFTではAutoModelForCausalLM.from_pretrainedでthinkingmachines/Inkling-2-Miniを読み込み、PeftModel.from_pretrainedで本アダプターを適用する。piで使うvLLM手順では、hf downloadでvllm/以下を取得し、--enable-lora、--max-lora-rank 32、--tool-call-parser inkling、--reasoning-parser inkling、reasoning_effort noneを指定してサーバーを起動する。詳細なコマンドとmodels.json例はモデルカード参照。

## 変更履歴

- 2027-01-02: 初回登録
