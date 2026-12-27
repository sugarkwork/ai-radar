---
name: "llama.blood"
genre: "model-serving"
url: "https://github.com/Heman10x-NGU/llama.blood"
repo: "Heman10x-NGU/llama.blood"
license: "MIT"
stars: 198
language: "Python"
created: "2026-12-25"
updated: "2026-12-26"
forks: 22
open_issues: 14
commits_30d: 40
commit_cadence: "daily"
commits_90d: 40
size_kb: 8089
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/q970270495/status/2137152765621305677"]
fetched_at: "2026-12-27T14:17:35.507928+00:00"
---

# llama.blood

## 出来ること

- 公式READMEによると、GGUF形式のモデルを読み込むローカル推論エンジンで、ターミナル用CLIとOpenAI・Anthropic API互換サーバーを提供する。共有プロンプトを使う最大16エージェントの実行にも対応すると説明されている。README記載の対応モデルはLlama 3.2、Llama 3.1、Qwen3で、重み形式はQ4_0、Q4_1、Q4_K、Q6_K、Q8_0、F16、BF16。

## 目的・背景

- 作者は、長い共有プロンプトを複数エージェントが読む際のKVキャッシュ読み込みをまとめ、推論を効率化する目的を説明している。README掲載のベンチマークでは、単一利用時はllama.cppが全HTTP行で高速であり、大型モデルではllama.cppが約1.4〜1.6倍高速、NVIDIA上の一部条件ではvLLMが両者を上回るとも記載されている。これらはREADME内の作者による報告で、独立した実測ではない。

## 依存関係

- Blood 0.0.22が必要。LinuxでCUDAを使う場合はCUDAカーネルのビルド手順があり、NVIDIA GPUとnvccが必要。推論には別途GGUFモデルファイルを用意する。

## 実行条件

- README記載の条件は、Apple Silicon搭載MacとmacOS 15以降、またはNVIDIA GPUとnvccを備えたx86-64 Linux。READMEのクイックスタートはBlood依存関係の取得、ビルド、GGUFモデルの配置を案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順は、リポジトリをcloneし、`models`にGGUFファイルを置き、Linuxでは`bash tools/build_cuda.sh`を実行、`blood pkg fetch`で依存関係を取得してから、`blood build bcpp.main --release -o blood_cpp`と`blood build llama_blood_server.main --release -o llama-blood-server`でビルドする。CLIの例は`./blood_cpp generate models/l32-3b-q4_0.gguf --chat --prompt "Name three rivers." -n 200`。サーバーは`./llama-blood-server models/l32-3b-q4_0.gguf`で起動する。

## 変更履歴

- 2026-12-27: 初回登録
