---
name: "Tess-4.5-Qwen4-35B-A3B-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/migtissera/Tess-4.5-Qwen4-35B-A3B-GGUF"
model: "migtissera/Tess-4.5-Qwen4-35B-A3B-GGUF"
license: "apache-2.0"
downloads: 8933
likes: 2
created: "2026-12-24"
updated: "2026-12-25"
flags: []
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/ren_ai_coach/status/2138438306761253052"]
fetched_at: "2026-12-31T21:02:41Z"
---

# Tess-4.5-Qwen4-35B-A3B-GGUF

## 出来ること

- Qwen4-35B-A3Bを基にしたエージェント型コーディング向けGGUF配布。作者はllama.cppでのPLE読み込み、画像入力用vision projector、MTP投機的デコードを案内している。作者掲載のベンチマーク・速度値は配布者による報告。

## 目的・背景

- モデル本体の量子化ファイルに、共有PLE shardを組み合わせて実行する構成。配布ページではPLEを別ファイルとして共有し、llama.cppから遅延メモリマップで読み込む方法を説明している。

## 収録ファイル

- モデル本体はQ4_K_M 21.4 GB、Q6_K 28.8 GB、Q8_0 37.3 GB。共有PLE shardはQ8_0 21.8 GBで必須。画像入力用BF16 vision projectorは903 MB、MTP draft headはQ8_0 2.0 GBまたはBF16 3.8 GBで任意。サイズは配布ページの記載値。

## 実行条件

- PLEおよびMTPを使う場合は、--pleと--spec-type draft-mtpに対応したQwen4対応upstream llama.cppが必要。配布者の目安は、Q4_K_Mが32–64 GB以上のMacまたは24–32 GB以上のGPU、Q6_Kが48–64 GB以上、Q8_0が64 GB以上。実際のメモリ使用量はコンテキスト長やKV cache、任意ファイル等に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページのllama-server例ではモデル本体を-m、PLEを--pleと-lzm autoで指定し、画像入力には-mm、MTPには--spec-type draft-mtpと-mdを加える。例では-c 131072、-np 1も指定。ツール利用時は実際のtool定義を渡し、作業ディレクトリをsystem promptに記載するよう作者が案内している。

## 変更履歴

- 2026-12-31: 初回登録
