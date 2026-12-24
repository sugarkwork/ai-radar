---
name: "Qwen3.8-27B-NariQ-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF"
model: "nari-labs/Qwen3.8-27B-NariQ-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "BF16との比較値と実行性能は配布者による報告で、独立した再現確認はしていない。配布者の評価ではDeepSWE v1.1（113課題×3回）の平均完了課題数はBF16 45.0、3-bit 46.3、2.5-bit 47.3、2-bit 32.3。元投稿の44/47/46/33とは一致せず、カード記載の評価条件・値を採用した。実行にはNariQ対応の作者版llama.cppが必要で、通常版llama.cpp、Ollama、LM Studioは新しいテンソル型をまだ読み込めないと記載。必要VRAMはコンテキスト長等で変わり、カードの例では24 GB GPUで3-bit約135K、2.5-bit約160K、2-bit約184Kコンテキスト。"
downloads: 67527
likes: 261
created: "2026-11-20"
updated: "2026-11-25"
type: "model"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2133785571843768572"]
fetched_at: "2026-12-24T10:43:33.928823+00:00"
---

# Qwen3.8-27B-NariQ-GGUF

## 出来ること

- Qwen3.8-27BをNariQ方式で3、2.5、2 bits per weightに量子化したGGUFモデルを配布。作者の評価では3-bitと2.5-bitが複数の長時間エージェント課題等でBF16相当のスコアを示し、2-bitは低下。

## 目的・背景

- 作者は、長い文脈で複数ステップのツール利用を行うエージェントでは、通常の短文テキストで較正する量子化だけでは不十分として、実際のcoding-agent trace由来のトークンで較正するtrellis-coded post-training quantization（PTQ）を説明している。評価結果は作者による報告である。

## 収録ファイル

- 3.0bpw GGUF（10.12 GB）、2.5bpw（8.44 GB）、2.0bpw（6.75 GB）と、3種共通のBF16 vision projector（0.93 GB）。ライセンスはベースモデルを継承するApache-2.0とモデルカードに記載。

## 実行条件

- NariQ対応の作者版llama.cppが必要。モデルカードのQuickstartはLinux、NVIDIA GPU、driver 570以降を案内し、3-bitを含む例では24 GB GPUで約135Kコンテキスト、全262Kコンテキストでは約30 GBを目安としている。必要メモリは量子化bit数・コンテキスト長・vision projector等で変化する。対応GPUや速度には制約があり、詳細は配布者のKnown limitsを参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者版llama.cppのREADMEに従いランタイムを用意し、モデルカードのQuickstartにあるrun.shを取得して、Linux/NVIDIA環境で `bash run.sh 3.0`（2.5または2.0も指定可能）を実行する方法が掲載されている。自分で起動する例では、GGUFとBF16 mmprojを取得し、`llama-server -m Qwen3.8-27B-NariQ-3.0bpw.gguf --mmproj Qwen3.8-27B-NariQ-mmproj-BF16.gguf -ngl 99 -c 131072 --jinja --port 8080 --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0` を使う。

## 変更履歴

- 2026-12-24: 初回登録
