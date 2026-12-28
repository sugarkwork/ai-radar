---
name: "ETA-RL-27B"
genre: "agent-framework"
url: "https://huggingface.co/OpenMOSS-Team/ETA-RL-27B"
model: "OpenMOSS-Team/ETA-RL-27B"
license: "apache-2.0"
downloads: 107
likes: 6
created: "2026-12-26"
updated: "2026-12-26"
flags: []
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/vzcode/status/2137370480835260855"]
fetched_at: "2026-12-28T03:23:18+00:00"
---

# ETA-RL-27B

## 出来ること

- 多視点のRGB/RGB-D画像とロボットの関節・本体状態を入力として、長時間の操作タスクを扱う27Bのマルチモーダル具身エージェント。Clean MCP制御インターフェースを通じてシミュレーションや実ロボット環境と連携し、pi、Codex、kimi_code、opencode、deepseek_harnessで利用できるとモデルカードに記載されている。実ロボットでの同等性能は保証されない。

## 目的・背景

- Qwen3.8-27Bをファインチューニングし、end-to-end verifiable reinforcement learning（RLVR）で学習したと配布者は説明している。モデルカード掲載の評価では、BF16チェックポイントを5つのコーディングハーネスと決定論的オフライン検証器で評価し、438タスク・2,190エピソードで全体成功率79.27%。VLABenchの未見5トラックでは190/250（76.00%）、ベースモデルは59/247（23.89%）と報告されている。これらは配布者による評価結果であり、物理ロボットや量子化版での結果を示すものではない。

## 収録ファイル

- 公式リポジトリには非量子化BF16のHugging Faceチェックポイント（RL Step 436、Safetensors 8 shard）が含まれる。重みのほか、モデル設定、生成設定、processor設定、tokenizer、chat template等が必要と記載されている。

## 実行条件

- モデルカードにはTransformers、vLLM、SGLangでの利用例がある。構成はQwen3_5ForConditionalGeneration、BF16、最大コンテキスト長262,144トークンと記載。ハードウェア要件の具体値は確認できない。実ロボットへ適用する前にシミュレーションで動作を検証し、独立したハードウェア安全制限と人間の監督を維持するよう作者が案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face公式例では、Transformersで`pipeline("image-text-to-text", model="OpenMOSS-Team/ETA-RL-27B")`を使う方法、または`AutoProcessor`と`AutoModelForMultimodalLM`でロードする方法を掲載。vLLMでは`vllm serve "OpenMOSS-Team/ETA-RL-27B"`でサーバーを起動する例もある。マルチモーダルなツール呼び出しプロンプトは同梱の`chat_template.jinja`と`processor_config.json`に沿って整形するよう記載されている。

## 変更履歴

- 2026-12-28: 初回登録
