---
name: "Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF"
genre: "model-serving"
url: "https://huggingface.co/tenet-lab/Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF"
model: "tenet-lab/Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "保持率96.5%、12–16 GB環境での動作などはモデルカード記載の主張で、独立した実機検証は確認していない。"
downloads: 9847
likes: 1
created: "2026-12-06"
updated: "2026-12-23"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ai_hakase_/status/2130166239951491451"]
fetched_at: "2027-01-02T07:31:48Z"
---

# Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF

## 出来ること

- Qwen3.6-35B-A3Bを基にしたGGUF形式のMoEモデル。モデルカードは、llama.cpp、Ollama、vLLM、Docker Model Runnerなどでの利用例を掲載し、llama.cpp向けにQ4_K_Mを指定するコマンドを案内している。圧縮後の総パラメータ数や量子化ファイルのサイズ、評価条件もモデルカードに記載されている。

## 目的・背景

- 配布者の説明では、活性化に基づくREAP MoE圧縮、Top-64 Teacher Forward-KL蒸留、Task-Matched CKA-GGUFを組み合わせ、元モデルより小さい配布形態を目指したもの。配布者はコーディング・数学精度の保持率を報告しているが、ここでは独立評価として確認していない。

## 収録ファイル

- GGUF量子化ファイルを配布。モデルカードはQ4_K_Mを9.74 GiB、IQ3_Mを7.23 GiBと記載し、mmproj-model-f16.ggufの保持にも触れている。

## 実行条件

- モデルカードは12–16 GB級のGPUや16 GB Apple Silicon Macでの利用を主張している。実際の必要メモリや速度は実機で確認していない。llama.cppのmacOS/Linux向け導入例とWindows向けWinGet例がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでは `llama serve -hf tenet-lab/Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF:Q4_K_M` でサーバーを起動し、`llama cli -hf tenet-lab/Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF:Q4_K_M` で端末から利用する手順が掲載されている。Ollamaでは `ollama run hf.co/tenet-lab/Tenet-Qwen3.6-16B-A3B-Compact-Terse-Unslop-v4-GGUF:Q4_K_M` の例がある。

## 変更履歴

- 2027-01-02: 初回登録
