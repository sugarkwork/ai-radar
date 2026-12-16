---
name: "Vultr Qwen3.5-122B-A10B GGUF（IQ3_S）"
genre: "model-serving"
url: "https://huggingface.co/vultr/Qwen3.5-122B-A10B-GGUF"
model: "vultr/Qwen3.5-122B-A10B-GGUF"
license: "apache-2.0"
downloads: 2501
likes: 0
created: "2026-10-28"
updated: "2026-10-28"
flags: ["unverified"]
risk_notes: "64GBでの動作可否、8Kコンテキスト時の必要メモリ、UMA環境でのOS使用領域は確認できていない。投稿者はこれらを推算としている。"
type: "model"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/ren_ai_coach/status/2132962692574982226"]
fetched_at: "2026-12-16T18:42:13Z"
---

# Vultr Qwen3.5-122B-A10B GGUF（IQ3_S）

## 出来ること

- Qwen3.5-122B-A10Bを基にVultrが作成したGGUF量子化モデル。配布ページでは全122Bパラメーター、10B active、MoE構成、262Kトークンのコンテキスト長と説明されている。IQ3_S版のファイルサイズは58.40 GB。画像入力用のvision encoderも配布ページに記載されている。これらは配布元の説明であり、当該量子化版の実機性能を独立に確認した結果ではない。

## 目的・背景

- 候補投稿はIQ3_S版をVRAM別ローカルLLM候補として紹介し、64GBでの利用と8K運用を推算として挙げている。配布元は量子化ごとのベンチマークやbf16との比較を案内しているが、投稿の64GB条件と8Kメモリ見積もりを裏付ける記載は確認できなかった。

## 収録ファイル

- 配布ページの量子化一覧にはQ5_K_M、Q4_K_M、IQ3_M、IQ3_Sがあり、IQ3_Sは58.40 GB。別途、画像用のmmproj-f16.gguf（909 MB）と、投機的デコード用のMTP Q8_0ファイルも説明されている。

## 実行条件

- 配布ページにはllama.cppのほか、vLLM、Ollama、Docker Model Runnerなどの起動例がある。llama.cppの基本例は `llama-server -hf vultr/Qwen3.5-122B-A10B-GGUF:Q4_K_M`。候補で挙げられたIQ3_Sを使う場合は、コマンド末尾の量子化タグをIQ3_Sに合わせる必要がある。必要VRAMや対応OS・GPUの最低条件はページに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama.cpp例では、インストール後に `llama serve -hf vultr/Qwen3.5-122B-A10B-GGUF:Q4_K_M` でローカルOpenAI互換サーバーを起動するか、`llama cli -hf vultr/Qwen3.5-122B-A10B-GGUF:Q4_K_M` でCLI推論を行う。IQ3_S版を選ぶ場合は量子化タグを変更する。これは配布元が示す手順であり、この環境での実行確認はしていない。

## 変更履歴

- 2026-12-16: 初回登録
