---
name: "Muse-Glimmer-1.5-30B-CHiPS-Abliterated-JP-Agent-GGUF"
genre: "other"
url: "https://huggingface.co/Aikimi/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-JP-Agent-GGUF"
model: "Aikimi/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-JP-Agent-GGUF"
license: "apache-2.0"
downloads: 5081
likes: 4
created: "2026-12-23"
updated: "2026-12-23"
flags: ["unverified"]
risk_notes: "評価値は配布者自身の記載で、独立した再現確認はしていない。見送り条件での誤実行が16GB IQ4_XSとMac32GBで各1件、24GB Q5_K_Mで2件報告されており、外部送信・決済・予約・データ変更を伴うツールには事前承認と引数検証が必要。DFlash-2使用時はMac32GB Q4_K_Mが9問中8問となり、通常デコードの9問から1問減少。MacBook Air実機での速度・温度・メモリ使用量は未計測。"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/AiWithYou1/status/2135912802246336753"]
fetched_at: "2026-12-24T18:13:17Z"
---

# Muse-Glimmer-1.5-30B-CHiPS-Abliterated-JP-Agent-GGUF

## 出来ること

- Muse-Glimmer-1.5-30Bをベースにした28BパラメータのGGUFテキスト生成モデル。配布者は日本語性能、複数手順処理、ツール呼び出しと思考効率の強化を目的として作成したと説明。16GB VRAM向け2形式、MacBook Air 32GB向け、24GB VRAM向けの計4形式を掲載し、llama.cpp等の起動例を案内している。

## 目的・背景

- 配布者の説明では、KujirachanのCHiPS-Abliterated版を基に、CHiPS変更部分の保持を図りながらQLoRA追加学習と混合精度量子化を行い、日本語・エージェント処理・ツール呼び出し・思考効率を調整した派生モデル。

## 収録ファイル

- 配布ページには16GB IQ4_XS（13.971 GiB）、16GB IQ3_M（12.985 GiB）、Mac32GB Q4_K_M（16.177 GiB）、24GB Q5_K_M（19.179 GiB）の4形式を掲載。推奨環境とファイル名はモデルカードを参照し、SHA256SUMSとの照合を案内している。

## 実行条件

- 配布元の評価例はllama.cpp b13528を使用。16GB版はCUDA・16K文脈・f16 KV、24GB版はCUDA・32K文脈・f16 KVの例を掲載。Mac向けにはApple Silicon・32GBメモリ用ランチャーがあるが、MacBook Air実機での速度・温度・メモリ使用量は未計測と記載。必要メモリや挙動は量子化形式、文脈長、KV設定、画像入力等で変わる。

対応言語: 配布ページは日本語と英語のタグを付与し、日本語・英語の評価結果を掲載。その他の対応言語範囲はモデルカード上の確認情報から特定できない。（出典: https://huggingface.co/Aikimi/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-JP-Agent-GGUF）
日本語対応: 日本語対応をうたう派生モデル。配布者記載の日本語PPL比較・日本語課題評価があるが、独立した再現確認はしていない。（出典: https://huggingface.co/Aikimi/Muse-Glimmer-1.5-30B-CHiPS-Abliterated-JP-Agent-GGUF）

## 使い方

- モデルカードにllama.cpp、vLLM、Ollama等の起動例がある。llama.cppの例は `llama-server -m <GGUFファイル名> --host 127.0.0.1 --jinja -ngl 99 -c 16384 -ctk f16 -ctv f16 --chat-template-kwargs '{"reasoning_effort":"low"}'`。形式に応じたファイル名・文脈長・GPU設定を選ぶ。DFlash-2や画像入力には追加ファイルと設定が必要。配布者の評価ではDFlash-2使用時、Mac32GB Q4_K_Mは9問中8問、24GB Q5_K_Mは9問中9問だった。

## 変更履歴

- 2026-12-24: 初回登録
