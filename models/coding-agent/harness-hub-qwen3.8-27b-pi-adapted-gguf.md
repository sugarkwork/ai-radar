---
name: "Qwen3.8-27B · pi (LoRA, GGUF)"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted-GGUF"
model: "harness-hub/Qwen3.8-27B-pi-adapted-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "掲載された評価値はBF16アダプターをvLLMで動かした際の作者報告。配布GGUFはllama.cppで再評価されておらず、量子化後の性能は不明。"
downloads: 14254
likes: 93
created: "2026-11-16"
updated: "2026-11-27"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/mingzi206/status/2123425058869891491"]
fetched_at: "2026-12-25T04:21:49+00:00"
---

# Qwen3.8-27B · pi (LoRA, GGUF)

## 出来ること

- pi向けに強化学習したQwen3.8-27BのLoRAをGGUF形式で配布。llama.cppで統合済みモデルを起動するか、ベースモデルに別添のLoRAを適用できる。

## 目的・背景

- 作者はpiのソフトウェア開発・ターミナル作業向けに、thinkingを無効にした運用を推奨。元のBF16評価ではSWE-bench Proの難問51件で39.2%から64.7%、Terminal-Bench 2.1で39.5%から55.8%と報告している。GGUF自体の評価値ではない。

## 収録ファイル

- Qwen3.8-27B-pi-Q8_0.gguf（28.6 GB）は統合後に量子化したモデル。Qwen3.8-27B-pi-lora-F16.gguf（319 MB）は単独のLoRAアダプター。

## 実行条件

- 配布カードはllama.cppを使用。単独アダプターには対応するQwen3.8-27BのGGUFベースが必要。作者はQ8_0を推奨し、より低ビットの量子化では学習時の挙動から離れる可能性を説明している。最低RAM・VRAM要件は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 統合版はllama serve -hf harness-hub/Qwen3.8-27B-pi-adapted-GGUF:Q8_0 に --chat-template-kwargs '{"enable_thinking": false}' と -c 65536 --alias qwen3.8-pi を指定する。別添LoRAの場合はベースとアダプターをhf downloadで取得し、llama serve -m にベース、--lora にアダプターを指定する。pi接続にはカード記載のpi-llamaを導入し、pi --model llama-cpp/qwen3.8-pi で指定する。

## 変更履歴

- 2026-12-25: 初回登録
