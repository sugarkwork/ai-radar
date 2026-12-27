---
name: "nari-llama.cpp"
genre: "model-serving"
url: "https://github.com/nari-labs/nari-llama.cpp"
repo: "nari-labs/nari-llama.cpp"
stars: 74
forks: 13
open_issues: 10
size_kb: 464111
language: "C++"
created: "2026-11-16"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2124981239493054477"]
fetched_at: "2026-12-27T18:08:19.167432+00:00"
---

# nari-llama.cpp

## 出来ること

- Nari Labsのllama.cpp fork。NariQモデルと既存の標準GGUFモデルをローカルで推論できる。READMEにはQwen4-35B-A3B、Qwen3.8-27Bの起動方法に加え、画像入力、OpenAI互換クライアント、Linux・Windows・Apple Silicon・Dockerの案内がある。

## 目的・背景

- READMEによると、NariQはtrellis quantizationを使い、推論中の重みをGPU上で圧縮して保持する。README記載のメモリ値やベンチマーク結果は作者側の報告であり、ここでは独立実測として扱わない。

## 依存関係

- 起動方法により異なる。Qwen4-35B-A3Bの案内はLinux x86-64、AVX2、NVIDIA driver 580以上、compute capability 8.6・8.9・9.0、uvを指定。Qwen3.8-27BのLinux launcherはNVIDIA driver 570以上、compute capability 8.0以上、curlを指定し、モデル・サーバーの取得にhf CLIまたはcurlを利用する。Docker手順はNVIDIA Container Toolkitを必要とする。

## 実行条件

- README掲載のQwen4-35B-A3B手順はLinux x86-64向けで、モデル起動時に重み等をダウンロードする。Qwen3.8-27BはLinux手順のほかApple Silicon向けMetal quickstart、実験的なWindows手順、Docker手順が案内されている。Linuxバイナリにはglibc 2.34以上、GLIBCXX_3.4.30を含むlibstdc++、libgompが必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQwen3.8-27B Linux例：`curl -fsSLO https://github.com/nari-labs/nari-llama.cpp/releases/download/b12974-nariv1/run.sh` の後、`bash run.sh 3.0` を実行する。テキスト専用の小さい構成は `bash run.sh 2.5 --no-vision`。この手順はモデルとサーバーをダウンロードする。

## 変更履歴

- 2026-12-27: 初回登録
