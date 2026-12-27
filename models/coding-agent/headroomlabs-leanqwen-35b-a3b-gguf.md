---
name: "LeanQwen-35B-A3B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/headroomlabs/LeanQwen-35B-A3B-GGUF"
model: "headroomlabs/LeanQwen-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 27729
likes: 20
created: "2026-12-09"
updated: "2026-12-12"
flags: ["unverified"]
risk_notes: "評価は作者側による80件の保留バグ修正タスク・各1回の試行で、解決率差は信頼区間上ノイズの範囲と記載。タスクは単一コードベース由来で、GGUF量子化版はベンチマーク再評価されておらず、Q4_K_Mのスモークテストのみ。一般タスクでの挙動は測定されていない。カードは評価費用にQwen4ホステッド価格を使っており、記載の削減率をローカル実行時の費用効果として一般化できない。"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131314080250052888"]
fetched_at: "2026-12-27T18:43:23Z"
---

# LeanQwen-35B-A3B-GGUF

## 出来ること

- Headroom LabsはQwen4-35B-A3Bをcoding-agentタスク向けに微調整し、少ないターンと思考量で解くことを目的にしたと説明している。このリポジトリのGGUFはテキスト専用で、画像・動画入力には対応しない。

## 目的・背景

- 作者の説明では、Qwen4とDeepSeek V4の教師実行から得た解決済みエージェント実行を用い、attention、linear-attention、shared-expert投影にrank-16 LoRAを適用。量子化前にLoRAをfp32の基盤重みに統合し、routed experts、router、embeddings、LM headは変更していない。

## 収録ファイル

- Q4_K_M（36.1 GB）、分割保存のQ8_0（合計60.0 GB、2パート）、imatrix付きIQ4_NL（35.8 GB）。Q8_0はフォルダ全体を取得し、先頭パートを指定する手順がカードにある。IQ4_NLではrouted expertsをIQ4_NL、複数の敏感なテンソルをQ8_0、routerとnormをF32で保持すると記載。

## 実行条件

- カードはllama.cppのmacOS/LinuxおよびWindows向け導入例を掲載し、llama.cpp、Ollama、LM Studio等での利用手順を案内している。具体的な必要RAM/VRAMや最低GPU要件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例では `llama-server -m LeanQwen-35B-A3B-Q4_K_M.gguf --jinja --reasoning-format deepseek -c 32768 --port 8080` でサーバーを起動し、CLI例では `llama-cli -m LeanQwen-35B-A3B-Q4_K_M.gguf --jinja -c 32768` を使う。OllamaではGGUFを参照するModelfileを作り `ollama create`、続けて `ollama run` を実行する手順がある。

## 変更履歴

- 2026-12-27: 初回登録
