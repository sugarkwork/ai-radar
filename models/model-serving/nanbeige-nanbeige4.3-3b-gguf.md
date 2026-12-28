---
name: "Nanbeige4.3-3B-GGUF"
genre: "model-serving"
url: "https://huggingface.co/Nanbeige/Nanbeige4.3-3B-GGUF"
model: "Nanbeige/Nanbeige4.3-3B-GGUF"
license: "apache-2.0"
downloads: 317343
likes: 507
created: "2026-12-08"
updated: "2026-12-09"
flags: ["unverified"]
risk_notes: "Redmi K70上の速度、Adreno 740向け独自ランタイム、帯域値、出力一致、Androidアプリの実装・サイズは配布元資料では確認できず、投稿者の報告。実用・再現性は未確認。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/mingzi206/status/2131021307039170849"]
fetched_at: "2026-12-28T00:54:57.339381+00:00"
---

# Nanbeige4.3-3B-GGUF

## 出来ること

- Nanbeige4.3-3BのGGUF量子化重みをローカル推論で利用できる。配布元はOllama、llama.cpp、LM Studioでの利用を案内し、llama.cppではCLI実行とOpenAI互換サーバー起動の例も掲載している。

## 目的・背景

- 配布元の説明では、Nanbeige4.3-3Bのローカル配置向け公式GGUF重み。ベースモデルは3B non-embedding parametersで、最大512Kコンテキストとされる。投稿者はRedmi K70での独自実装と性能を報告しているが、配布元資料でその実装や性能は確認できない。

## 収録ファイル

- 配布元の一覧にはBF16（7.77 GiB）、Q8_0（4.13 GiB）、Q6_K（3.47 GiB）、Q4_K_M（2.60 GiB）が記載されている。Q6_KはKVをK=q8_0/V=q5_1、Q4_K_MはK=q5_1/V=q5_1で量子化する設定が示される。

## 実行条件

- 配布元はllama.cpp v0.4.0以上（nanbeigeアーキテクチャ対応）を要求条件として記載。推奨メモリ目安はQ6_Kが8〜16 GB、Q4_K_Mが8 GB端末または長いコンテキスト向け。Redmi K70上の動作条件やAndroidアプリ要件は配布元資料に記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元のllama.cpp例: `llama-cli -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q6_K --jinja`。ページにはOllamaの`ollama run hf.co/Nanbeige/Nanbeige4.3-3B-GGUF:Q6_K`も掲載されている。KVキャッシュ量子化や推論設定は利用するランタイムとモデル設定に合わせる。

## 変更履歴

- 2026-12-28: 初回登録
