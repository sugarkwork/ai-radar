---
name: "Betelgeuse"
genre: "model-serving"
url: "https://github.com/Betelgeuse-AI/Betelgeuse"
repo: "Betelgeuse-AI/Betelgeuse"
license: "MIT"
flags: ["unverified"]
risk_notes: "投稿にある154 tok/s、reasoning時15–30 tok/s、1M context時92 tok/sは、添付READMEで確認できる範囲では裏付けられません。READMEはRTX 3060 12 GBでの利用と最大1,056,768 positionsのcontext capacityを記載していますが、投稿の各速度値とは区別しています。"
stars: 950
forks: 83
open_issues: 5
size_kb: 401046
language: "C++"
created: "2026-10-31"
updated: "2026-12-21"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/crazyMLguy/status/2135171917535760538"]
fetched_at: "2026-12-22T01:09:18.507279+00:00"
---

# Betelgeuse

## 出来ること

- READMEによると、Muse Glimmer 1.5 30BのFQ4-G256 GGUFを使い、DFlash-2またはSoloSpecのdraftモデルと組み合わせて推論サーバーを起動できます。READMEは12 GB GPUでの利用と最大1,056,768 positionsのcontext capacityを説明しています。

## 目的・背景

- READMEはBetelgeuseを、llama.cppを基に一般向けGPUで高スループットと長いcontextを目指すローカル推論エンジンと説明しています。

## 依存関係

- README記載のMuse Glimmer手順では、Hugging Face Hub CLIの`hf`でモデル配布物を取得し、`bel-server`で起動します。CUDA SM86対応のLinux x86-64バックエンドと、NVIDIA driver 580以上がインストール条件として記載されています。

## 実行条件

- READMEの全体的なインストール条件はLinux x86-64、NVIDIA SM86、driver 580以上です。Muse Glimmer 1.5 30Bの項目にはsingle-slot構成と、BasinKVによる最大1,056,768 positionsのcontext capacityが記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、まず`hf download Betelgeuse-AI/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF --local-dir ~/Models/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF`で配布物を取得します。続いて`bel-server -m ~/Models/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF/Muse-Glimmer-1.5-30B-FQ4-G256.gguf -c 262144 --parallel 1 --host 127.0.0.1 --port 18080 -a Muse-Glimmer-1.5-30B --temp 0 --glimmer-mode agent --glimmer-draft ~/Models/Muse-Glimmer-1.5-30B-Betelgeuse-GGUF/drafts/Muse-Glimmer-DFlash-mix.gguf`で起動します。READMEには推論生成を無効化する方法として`--reasoning off`も記載されています。

## 変更履歴

- 2026-12-22: 初回登録
