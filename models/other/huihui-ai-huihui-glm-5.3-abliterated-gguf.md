---
name: "Huihui-GLM-5.3-abliterated-GGUF"
genre: "other"
url: "https://huggingface.co/huihui-ai/Huihui-GLM-5.3-abliterated-GGUF"
model: "huihui-ai/Huihui-GLM-5.3-abliterated-GGUF"
license: "mit"
downloads: 60075
likes: 101
created: "2026-10-29"
updated: "2026-11-01"
flags: ["unverified"]
risk_notes: "モデルカードは安全性フィルタが大幅に低減され、機微または不適切な出力が生じうると説明している。出力の適切性は用途に応じて確認が必要。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/support_huihui/status/2116719947061809452"]
fetched_at: "2026-12-15T08:20:55Z"
---

# Huihui-GLM-5.3-abliterated-GGUF

## 出来ること

- 配布者は、zai-org/GLM-5.3をabliterationしたGGUFモデルと、Unsloth版GGUFへ適用するパッチを掲載しています。モデルカードには、入力モデルに応じた重みの選択、対象レイヤーの範囲（--start-layer、--end-layer）とexpert ablation（--ablate-experts）の設定例が記載されています。効果に関する「警告が少ない」「警告なし」等の説明は配布者の記述であり、独立した評価結果ではありません。

## 目的・背景

- 配布者の説明では、Transformersに頼らずllama.cppのGGUFモデルを使ってabliterationを行い、UnslothのGLM-5.3-GGUF向けに量子化済み重みを直接配布する代わりにパッチ方式を提供しています。

## 収録ファイル

- モデルカード記載のパッチは、Q2-1（6.45 GB、対応値0/1）とQ2-2（102.23 GB、対応値0/1/2）の2種類です。Q2-1はattn_outputとffn_down_shexp、Q2-2はそれらに加えてffn_down_expsを対象としています。カードにはpatch-unsloth-Q2ディレクトリ内のREADME-Unsloth.mdも案内されています。

## 実行条件

- モデルカードの例では、UnslothのGLM-5.3-GGUF、Hugging Faceのhfコマンド、パッチディレクトリ内のPythonスクリプトを使い、推論には最新版のllama.cppを指定しています。実行に必要なメモリ、OS、依存パッケージの詳細条件は確認できていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカードの例では、まず `hf download unsloth/GLM-5.3-GGUF --local-dir ./unsloth/GLM-5.3-GGUF --include "UD-IQ1_S/*"` と `hf download huihui-ai/Huihui-GLM-5.3-abliterated-GGUF --local-dir ./ --include "patch-unsloth-Q2/*"` で入力モデルとパッチを取得します。次に `python patch-unsloth-Q2/patch-unsloth-GLM-5.3-all.py --input-path unsloth/GLM-5.3-GGUF/UD-IQ1_S --patch-file patch-unsloth-Q2/Huihui-GLM-5.3-abliterated-GGUF-patch-Q2-1.gguf --output-path huihui-ai/Huihui-GLM-5.3-abliterated-GGUF/UD-IQ1_S --start-layer 0 --end-layer 77 --ablate-experts 2` を実行する例があります。推論例は `llama-cli -m huihui-ai/Huihui-GLM-5.3-abliterated-GGUF/UD-IQ1_S/GLM-5.3-UD-IQ1_S-00001-of-00006.gguf -c 262144` です。カードはQ2-2をexpert ablationに使うよう案内していますが、上記コマンド例のQ2-1と `--ablate-experts 2` の組み合わせは、カード記載のQ2-1対応値（0/1）と整合しません。実行時はカードの対応表とREADME-Unsloth.mdを確認してください。

## 変更履歴

- 2026-12-15: 初回登録
