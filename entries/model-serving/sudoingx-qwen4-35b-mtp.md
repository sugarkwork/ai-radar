---
name: "Qwen4-35B-A3B MTP"
genre: "model-serving"
url: "https://github.com/sudoingX/qwen4-35b-mtp"
repo: "sudoingX/qwen4-35b-mtp"
license: "Apache-2.0"
stars: 22
language: "Shell"
created: "2026-12-06"
updated: "2026-12-06"
forks: 6
open_issues: 4
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 4
size_kb: 26
archived: false
flags: ["unverified"]
risk_notes: "元投稿にある多言語の串語種・乱码を直すLoRA補丁と、MTPとの併用効果は、このリポジトリのREADMEでは確認できないため、本記事の確認済み情報に含めない。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/xiangxiang103/status/2129914303017038022"]
fetched_at: "2026-12-08T10:43:24.589076+00:00"
---

# Qwen4-35B-A3B MTP

## 出来ること

- UnslothのQwen4-35B-A3B GGUFに含まれるMTP予測ヘッドを、llama.cppの起動フラグで有効化する手順を紹介する。READMEにはRTX 3090とRTX 5090 laptopでの比較結果があるが、これは作者による報告。

## 目的・背景

- READMEによると、MTPは既定で無効。llama.cpp b12969以降で `--spec-type draft-mtp --spec-draft-n-max 2` を指定して有効化する。

## 依存関係

- README記載の実行例はUnslothのQwen4-35B-A3B GGUF（UD-IQ4_XS）とllama.cpp b12969以降を使用する。目安はGPU VRAM 24 GB、空きシステムRAM約12 GB（32 GBを快適な下限として記載）、ディスク32 GB。実行条件と容量はモデル、コンテキスト長、環境設定に依存する。

## 実行条件

- READMEは24 GB GPUでの利用を想定し、コンテキスト長やKVキャッシュの設定ごとにMTPが収まる上限を説明している。例示された高速設定はコンテキスト長131072、f16 KVキャッシュ。より長い設定ではキャッシュ量子化などが必要で、READMEの表では462848および1048576のプリセットはMTP無効。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例：`llama-server -m qwen4/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf -ngl 99 -fa on -c 131072 --parallel 1 --fit off --spec-type draft-mtp --spec-draft-n-max 2 --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0`。2番目のシャードは自動で読み込まれるとREADMEは説明している。モデルの取得には `hf download unsloth/Qwen4-35B-A3B-GGUF --include "UD-IQ4_XS/*" --local-dir qwen4` を案内。

## 変更履歴

- 2026-12-08: 初回登録
