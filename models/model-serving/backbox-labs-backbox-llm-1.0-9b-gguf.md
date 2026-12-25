---
name: "BackBox LLM 1.0 9B GGUF"
genre: "model-serving"
url: "https://huggingface.co/backbox-labs/BackBox-LLM-1.0-9B-GGUF"
model: "backbox-labs/BackBox-LLM-1.0-9B-GGUF"
license: "cc-by-nd-4.0"
downloads: 1
likes: 6
created: "2026-12-23"
updated: "2026-12-24"
flags: ["unverified"]
risk_notes: "CyberMetric-500などのベンチマーク値はBackBox Labsの報告で、独立再測定ではない。知識問題の結果であり、実際のセキュリティ診断での有効性を示すものではない。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2136326080613290280"]
fetched_at: "2026-12-25T11:19:29Z"
---

# BackBox LLM 1.0 9B GGUF

## 出来ること

- BackBox Labsは、端末でのセキュリティ作業向けの約9Bモデルとして公開。OpenAI Chat Completions APIのネイティブtool callsに対応し、エージェントクライアントがツールを渡すと、モデルがtool callを返す。実行するかどうかはクライアントが判断し、実行結果をモデルに戻して次の判断を促す。CyberMetric-500では459/500正解と報告されているが、ツールを使わない知識問題の結果であり、実際の診断性能を示すものではない。

## 目的・背景

- BackBox Labsが、端末上のエージェント作業向けに公開。主な利用環境としてBackBox Linuxを挙げ、Ubuntuにも対応すると案内している。

## 収録ファイル

- 公式資料にはGGUF 4-bit Q4_K_M、5.68 GBと記載。ライセンスはCC BY-ND 4.0。

## 実行条件

- 公式資料の推奨基準はNVIDIA GPUメモリ8 GB以上、BackBox LinuxまたはUbuntu、llama.cpp v1.2.0 build 13368。Q4_K_MのGPUメモリ使用量は6,745 MiB、コンテキスト長は49,152 tokensと記載。導入案内にはNVIDIAドライバー、Docker、NVIDIA Container Toolkitが必要とある。

対応言語: BackBox Labsは英語、イタリア語、スペイン語、フランス語、ドイツ語、ポルトガル語で質問し、ほぼ常に同じ言語で回答したと述べている。日本語対応は公式資料で確認できない。（出典: https://backbox.dev/en/backbox-llm.html）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 公式ガイドに従い、Hugging Faceからモデルファイルを取得して掲載のSHA-256で完全性を確認し、ガイドのllama-serverコマンドで起動する。OpenAI Chat Completions APIのネイティブtool callsに対応したクライアントを接続する。ツール実行はクライアント側が判断する。

## 変更履歴

- 2026-12-25: 初回登録
