---
name: "NVIDIA Nemotron 3.5 Bolt E4B GGUF"
genre: "model-serving"
url: "https://huggingface.co/unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF"
model: "unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF"
license: "other"
downloads: 655690
likes: 260
created: "2026-10-23"
updated: "2026-10-24"
flags: ["unverified"]
risk_notes: "投稿は「6GB RAM」と表現しているが、UnslothのガイドではE4Bは約6GBのシステムRAMまたは約4GB VRAMの目安とし、Q4_K_Mの重みファイルは6.18GBと記載。実際の必要メモリはコンテキスト長と実行環境で変わる。これらは資料上の説明であり、実用性・再現性は未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/UnslothAI/status/2113658964365971681"]
fetched_at: "2026-12-15T08:23:06Z"
---

# NVIDIA Nemotron 3.5 Bolt E4B GGUF

## 出来ること

- GGUF形式のNemotron 3.5 Bolt E4Bをローカル推論に利用できる。Hugging Faceのモデルカードにはllama.cppでのローカルサーバー起動とCLI推論の手順があり、Unslothは画像入力、マルチターンのツール呼び出し、設定可能な推論モード、最大64Kコンテキストを説明している。これらの機能・性能は資料の記載であり、独立した実測ではない。

## 目的・背景

- Unslothの説明では、モデルはGemma 4 E4Bをベースにした8Bパラメータ（4B有効）のモデル。用途としてローカルアシスタント等を挙げている。

## 収録ファイル

- モデルカードのファイル一覧にはBF16 GGUF、複数のUnsloth Dynamic量子化GGUF、DFlash GGUF、画像用プロジェクタ（mmproj）などがある。例としてUD-Q4_K_XLは約5.06GB。別途mmprojが必要な構成や入力機能があるため、用途に応じて対象ファイルを確認する。

## 実行条件

- モデルカードはllama.cppのほか、vLLM、Ollama、Docker Model Runner等の利用例を掲載。llama.cppではmacOS/Linux向けインストール手順とWindowsのWinGet手順を示す。UnslothはE4Bの目安を約6GB RAMまたは約4GB VRAMとしているが、必要メモリはコンテキスト長・実行環境で変動する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 例（モデルカード記載、llama.cpp）：macOS/Linuxでは `curl -LsSf https://llama.app/install.sh | sh`、Windowsでは `winget install llama.cpp` で導入し、`llama serve -hf unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:UD-Q4_K_XL` でローカルのOpenAI互換サーバーを起動する。CLIで直接実行する場合は `llama cli -hf unsloth/NVIDIA-Nemotron-3.5-Bolt-E4B-GGUF:UD-Q4_K_XL`。これは配布元カードに記載された手順で、実用・再現性は未確認。

## 変更履歴

- 2026-12-15: 初回登録
