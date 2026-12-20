---
name: "Hy3-GGUF (AngelSlim)"
genre: "other"
url: "https://huggingface.co/AngelSlim/Hy3-GGUF"
model: "AngelSlim/Hy3-GGUF"
license: "apache-2.0"
downloads: 27096
likes: 182
created: "2026-07-13"
updated: "2026-07-21"
flags: ["unverified"]
risk_notes: "READMEの推奨GPU構成・メモリ量は配布者の記載であり、独立した実機検証ではない。ハードウェアやビルド条件による動作・再現性は未確認。モデルの対応自然言語も確認できる一次資料の記載が見当たらず不明。"
type: "model"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/ai_hakase_/status/2122118210568773861"]
fetched_at: "2026-12-20T03:28:30.965367+00:00"
---

# Hy3-GGUF (AngelSlim)

## 出来ること

- TencentのHy3を低ビット量子化したGGUFモデルを配布する。モデルカードにはllama.cppでのローカル推論サーバー起動とCLI実行、vLLMでのサーバー起動例がある。配布者はMTP自己投機デコーディング対応版も収録すると説明している。

## 目的・背景

- 配布者は、llama.cpp向けのHy3低ビット量子化版と、校正データから独自量子化を作成するための混合精度レシピを提供する目的を記載している。Tencentのベースモデル資料ではHy3を総計295BパラメータのMoEモデルと説明している。

## 収録ファイル

- READMEにはIQ1_M、Q2_K_XL、Q3_K_M、Q4_K_MのGGUFと、MTP付き・なしの各ファイルが掲載されている。例としてQ4_K_Mは約182 GB（MTPなし）、約185 GB（MTP付き）、IQ1_Mは約89.4 GB（MTPなし）、約91.8 GB（MTP付き）とモデルカードのファイル一覧に表示される。

## 実行条件

- READMEは、現行のllama.cppでhy_v3対応が含まれるコミット（PR #25395取り込み後）を使い、利用環境に応じてCUDA・Metal・CPU向けにビルドするよう案内している。配布者の推奨例はH20 GPU 1～4枚で、量子化形式やMTP利用により必要メモリが異なる。記載されたGPU構成やメモリ量は配布者の推奨で、独立検証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppの場合、README記載の例では `llama-server -m /path/to/Hy3.gguf -ctk q8_0 -ctv q8_0 -fa on -c 65536` で通常サーバーを起動する。MTP付きGGUFでは `--spec-type draft-mtp` 等を加える例もある。モデルカードには `llama serve -hf AngelSlim/Hy3-GGUF:Q4_K_M`、または `llama cli -hf AngelSlim/Hy3-GGUF:Q4_K_M` の起動例もある。

## 変更履歴

- 2026-12-20: 初回登録
