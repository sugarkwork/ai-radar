---
name: "Ternary Bonsai 2.5 27B Uncensored GGUF"
genre: "model-serving"
url: "https://huggingface.co/AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-GGUF"
model: "AtomicChat/Ternary-Bonsai-2.5-27B-Uncensored-GGUF"
license: "apache-2.0"
downloads: 142575
likes: 260
created: "2026-11-24"
updated: "2026-11-24"
flags: ["unverified"]
risk_notes: "AtomicChatの掲載評価は短い英語プロンプト24件の応答冒頭と500問のMMLU標本に限られ、元モデルのツール使用・コーディング・長文脈評価がこの編集版にも当てはまるとは確認されていない。実行には指定されたPrism ML llama.cpp forkが必要。"
type: "model"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2125560130276327436"]
fetched_at: "2026-12-28T23:00:57Z"
---

# Ternary Bonsai 2.5 27B Uncensored GGUF

## 出来ること

- ローカルのllama.cppサーバーまたはCLIから、AtomicChat版のTernary Bonsai 2.5 27Bを実行できる。配布ページは単体PTQ1_0 GGUFを5,993,834,848 bytesと記載。作者のガイドにはAtomic Chat経由の接続、CLI起動例、コンテキスト長とメモリ調整の手順がある。

## 目的・背景

- AtomicChatによるPrism MLの ternary モデルの編集版。作者は拒否応答の挙動を変える目的で重みを編集したと説明している。作者評価では、24件の短い英語プロンプトの応答冒頭で編集版は拒否0/24、元モデルは24/24、500問のMMLU標本では編集版406/500、元モデル401/500。作者自身が、これらの結果は全プロンプトへの応答や正確性を保証せず、MMLU差も統計的に確定的な改善ではないと記載している。

## 収録ファイル

- 配布ページには単体の `Ternary-Bonsai-2.5-27B-Uncensored-PTQ1_0.gguf`（5.99 GB）、8.67 MBのLoRA GGUF、評価JSONファイルなどが掲載されている。単体GGUFは残差射影を ternary codes に焼き込んだものと説明される。LoRAを使う手順では別途Prism MLの元PTQ1_0が必要。

## 実行条件

- 単体PTQ1_0は作者ガイド指定のPrism ML llama.cpp fork（`prism-b12128-d7b2896`）を使用。ガイドにはLinux CUDA、macOS Metal、Linux CPU、Windows向けのビルド・実行条件がある。モデルファイルの容量に加えてKVキャッシュと計算バッファのメモリが必要で、作者は8 GB VRAMなら4,096 tokenから試す目安を掲載。262,144 tokenは継承された上限として記載されるが、この編集版での長文脈評価は未掲載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- ガイド記載の例では、指定revisionのGGUFを取得し、Prism ML forkの `llama-cli` または `llama-server` に `-m` で渡す。Atomic Chatに接続する場合はサーバーをloopbackで起動し、Base URLを `http://localhost:8080/v1` に設定する。メモリ不足時はコンテキストを8,192から4,096へ下げる、またはGPU offloadを減らす手順が示されている。配布物を実行した独立検証はしていない。

## 変更履歴

- 2026-12-28: 初回登録
