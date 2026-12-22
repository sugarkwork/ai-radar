---
name: "SolanaOS Lean Prover 7B (GGUF)"
genre: "coding-agent"
url: "https://huggingface.co/SolanaOS/lean-prover-7b-GGUF"
model: "SolanaOS/lean-prover-7b-GGUF"
license: "mit"
flags: ["unverified"]
risk_notes: "投稿者によるLean 4.36.0での証明検証成功、sorry/admitなし、定理文変更なし、14.21 tokens/secという報告は、モデルカードでは独立確認できない。モデルカードに記載されたQ4_K_MのCPU・8スレッドでの70.34 ± 3.43 t/sはprompt processing (pp512) の値であり、生成速度ではない。CPUの詳細も記録されていない。"
downloads: 3817
likes: 0
created: "2026-12-06"
updated: "2026-12-20"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0rdlibrary/status/2134371429667819878"]
fetched_at: "2026-12-21T16:58:29Z"
---

# SolanaOS Lean Prover 7B (GGUF)

## 出来ること

- DeepSeek-Prover-V2-7BをQ4_K_MまたはQ8_0に量子化したGGUFモデル。モデルカードはLean 4の証明生成と、Lean verifierを使うsorry-filling prover loopでの利用を案内している。これは配布者による説明であり、投稿者が報告した個別の証明成功や速度を独立に示すものではない。

## 目的・背景

- 配布者によるコミュニティ量子化で、新規の事前学習済みベースモデルではない。ベースモデルとしてDeepSeek-Prover-V2-7Bの指定revisionを挙げ、llama.cpp b13000を使った変換手順を説明している。

## 収録ファイル

- prover-q4_k_m.gguf (Q4_K_M、3.93 GiB) と prover-q8_0.gguf (Q8_0、6.84 GiB)。モデルカードはQ4_K_Mを小さい既定選択肢、Q8_0を同じ変換の高忠実度量子化と説明する。ライセンス欄はMITで、ベースモデルの著作権表示を含めるよう記載されている。

## 実行条件

- モデルカードにはllama.cppのmacOS/Linux向けインストールスクリプト、Windows向けWinGet、ソースビルド、Dockerの手順がある。Ollama、vLLM等の例も掲載される。Lean連携例はローカルllama-serverのOpenAI互換endpointにlean-proverを接続する構成。ハードウェア要件の具体的な推奨値は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードのllama.cpp例では、モデルを入手した後 `llama-cli -m prover-q4_k_m.gguf -c 4096 -n 1024 -p "Complete the Lean 4 proof."` で推論し、`llama-server -m prover-q4_k_m.gguf --port 8080 -c 4096` でサーバーを起動する。Lean連携例は `lean-prover prove Foo.lean --backend openai --base-url http://127.0.0.1:8080/v1 --model SolanaOS/lean-prover-7b-GGUF`。OllamaではGGUFを参照するModelfileを作成して `ollama create lean-prover-7b -f Modelfile`、続けて `ollama run lean-prover-7b` とする。いずれも配布者掲載の手順で、実行確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
