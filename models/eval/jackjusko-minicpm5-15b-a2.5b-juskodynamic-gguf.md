---
name: "JuskoDynamic — MiniCPM5-15B-A2.5B GGUF"
genre: "eval"
url: "https://huggingface.co/jackjusko/MiniCPM5-15B-A2.5B-JuskoDynamic-GGUF"
model: "jackjusko/MiniCPM5-15B-A2.5B-JuskoDynamic-GGUF"
license: "apache-2.0"
downloads: 3817
likes: 4
created: "2026-12-28"
updated: "2026-12-28"
flags: ["unverified"]
risk_notes: "KLD値と量子化の説明は配布者による報告です。評価データとプロトコルは掲載されていますが、独立した再測定は確認していません。動作条件の記載から個別環境での実行可否までは判断できません。"
type: "model"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/ai_hakase_/status/2137883363427934680"]
fetched_at: "2027-01-01T08:43:52.019245+00:00"
---

# JuskoDynamic — MiniCPM5-15B-A2.5B GGUF

## 出来ること

- MiniCPM5-15B-A2.5Bを元にした、テンソルごとに精度を割り当てる動的量子化GGUFを6種類配布。Q2_KからQ8_0までのファイルがあり、配布者はサイズと品質のトレードオフに沿う構成として説明しています。配布ページにはllama.cpp、Ollama、vLLMなどでの利用例があります。

## 目的・背景

- 配布者は、英語のエージェント利用を想定し、一般英語・数学・コード・ツール利用を含むimportance matrixで較正したと説明しています。各テンソルの精度割当てを決める内部スコアリング、較正の重み、探索実装は公開していないと記載されています。

## 収録ファイル

- GGUFはQ2_K（5.128 GB）、Q3_K_M（6.300 GB）、Q4_K_M（9.033 GB）、Q5_K_M（11.044 GB）、Q6_K（12.157 GB）、Q8_0（16.809 GB）。各ファイルは一様なプリセットではなく動的なテンソル別構成とされています。配布ページは、評価に使った10個のテキストスライスと評価プロトコルをeval/以下で公開していると案内しています。

## 実行条件

- 配布ページの例ではllama.cppを使い、Q4_K_Mを指定してllama serveまたはllama cliで起動します。OS別の例としてmacOS/LinuxのインストールスクリプトとWindowsのWinGetを掲載。必要なメモリ量や特定ハードウェアの要件は確認したページに明記されていません。MERNIKは別のGGUF量子化ツールで、READMEにはPython 3.10以上とllama.cppのllama-quantizeが必要とあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの例: `llama serve -hf jackjusko/MiniCPM5-15B-A2.5B-JuskoDynamic-GGUF:Q4_K_M` でローカルサーバーを起動、または `llama cli -hf jackjusko/MiniCPM5-15B-A2.5B-JuskoDynamic-GGUF:Q4_K_M` で端末から推論します。配布ページにはほかの対応アプリの利用例もあります。

## 変更履歴

- 2027-01-01: 初回登録
