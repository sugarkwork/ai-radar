---
name: "webAI TwIL-8B"
genre: "coding-agent"
url: "https://huggingface.co/webAI-Official/TwIL-8B"
model: "webAI-Official/TwIL-8B"
license: "other"
downloads: 105418
likes: 464
created: "2026-10-14"
updated: "2026-11-08"
flags: ["unverified"]
risk_notes: "カード記載の評価は配布元によるもので、競合モデルの数値には公表値を再実行せず引用したものが含まれる。評価注記では競合比較を方向性の参考として扱うよう記載されている。カード上の言語はEnglish。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127208404653601021"]
fetched_at: "2026-12-15T08:16:26Z"
---

# webAI TwIL-8B

## 出来ること

- 配布元のモデルカードは、数学、コード、指示追従向けの8.8Bテキスト生成・推論モデルと説明している。balancedとverboseの2種類があり、balancedは短めの推論、verboseは難しい問題で長めに推論する用途として案内されている。性能値は配布元の評価であり、GGUF版は評価に使われたbf16重みと小さな差が出る可能性がある。

## 目的・背景

- 配布元によると、IBM Granite 4.2 8Bを基に全パラメータSFTとGRPO/DAPO強化学習を行い、さらに推論長を考慮した学習でbalanced版を作成。カードは知識重視のベンチマークでは比較対象に劣るとするほか、Granite 4.2由来のものを除き安全性・選好調整をしていないと記載している。

## 収録ファイル

- モデルカード記載のbalanced Q4_K_M GGUFは4.98 GiB。bf16チェックポイントは各variant 16.38 GiB。verboseにはQ4_K_M 4.98 GiB、Q8_0 8.70 GiB、F16 16.38 GiBのGGUFが掲載されている。

## 実行条件

- 公式カードにTransformers、llama.cpp、Ollama等の実行例がある。カードはGranite 4.2対応のTransformers版を使用するよう案内し、Transformers 5.xではチャットテンプレートのreturn_dict=Trueが重要と説明している。Q4_K_M GGUFのサイズは4.98 GiBだが、必要VRAMはコンテキスト長等にも依存し、この記載だけから特定GPUでの適合は確定できない。

対応言語: モデルカード記載の対応言語は英語。（出典: https://huggingface.co/webAI-Official/TwIL-8B）
日本語対応: モデルカードは言語をEnglishと記載。日本語対応はカード上で確認できない。（出典: https://huggingface.co/webAI-Official/TwIL-8B）

## 使い方

- 公式カードのTransformers例では、AutoTokenizer.from_pretrainedとAutoModelForCausalLM.from_pretrainedでモデルを読み込み、apply_chat_templateで入力を整形してgenerateを呼び出す。GGUFはカード例の `llama-cli -hf webAI-Official/TwIL-8B --hf-file TwIL-8B-Q4_K_M-balanced.gguf -cnv -c 40960 -n 32768` で実行する。モデルカード記載の手順であり、この登録時点で実機実行はしていない。

## 変更履歴

- 2026-12-15: 初回登録
