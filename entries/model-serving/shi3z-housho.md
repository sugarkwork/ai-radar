---
name: "HOUSHO (鳳翔)"
genre: "model-serving"
url: "https://github.com/shi3z/housho"
repo: "shi3z/housho"
license: "Apache-2.0"
stars: 2
language: "C++"
created: "2026-12-19"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20730
archived: false
flags: ["unverified"]
risk_notes: "投稿記載の「64体の同時起動が124.6秒から6.3秒」は、確認できたREADME抜粋で裏付けを確認できません。READMEは一部の数値を開発測定とし、公式ベンチマークスコアではないと説明しています。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/twryunosuke/status/2136795410962534557"]
fetched_at: "2026-12-26T22:01:31.738212+00:00"
---

# HOUSHO (鳳翔)

## 出来ること

- READMEでは、1つのGPU上で1つのモデルインスタンスとスケジューラを使い、複数エージェントの状態、コンテキスト、fork、prefix snapshot、ツール、メモリを扱う推論ランタイムと説明されています。OpenAI形式のchat completionsリクエスト、セッション継続、コンテキストのforkにも触れています。

## 目的・背景

- 同じ重みからシステム側の工夫でより多くのタスクを解くことを目的に掲げ、コンテキストの再利用や複数エージェントの同時実行を挙げています。README抜粋には、decode時の64行の線形層処理について638.6 msから39.5 msへの開発測定値が掲載されています。READMEの説明では生成トークン毎秒にprompt処理は含まれず、ベンチマークタスクの測定は公式スコアではありません。

## 依存関係

- README記載の要件はLinux、CMake 3.20以上、OpenMP対応C++17コンパイラ、AVX2・FMA・F16C対応CPU、CUDA 12とNVML、NVIDIA A100 80GBです。エージェント実行にはDocker、ベンチマークタスクにはHarbor 0.30.0とタスクリポジトリが必要とされています。

## 実行条件

- READMEでは、実装カーネルの対象はSM80で、テスト済みGPUはNVIDIA A100 80GBのみと記載されています。デフォルトモデルはMuse Glimmer 1.5 30BのINT4 Q4_K GGUFで、以前のQwen系バックエンドも選択可能とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のビルド手順は `cmake -S . -B build-native -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc` の後に `cmake --build build-native -j` を実行します。起動例は `HOUSHO_NATIVE_KV_GIB=48 ./build-native/housho-serve --seqs 48 --port 8088 --data serve-data` です。モデルの取得・実機での手順再現はこの確認では行っていません。

## 変更履歴

- 2026-12-26: 初回登録
