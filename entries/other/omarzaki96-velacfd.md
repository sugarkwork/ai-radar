---
name: "VelaCFD"
genre: "other"
url: "https://github.com/OmarZaki96/VelaCFD"
repo: "OmarZaki96/VelaCFD"
license: "unknown"
stars: 12
language: "C++"
created: "2026-12-02"
updated: "2026-12-26"
forks: 2
open_issues: 34
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 122387
archived: false
flags: ["unverified"]
risk_notes: "README上では商用利用に所有者の書面承認が必要。README記載の性能・互換性・検証結果は作者の説明であり、独立実測ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tokufxug/status/2136640650024271984"]
fetched_at: "2026-12-26T10:33:55.835858+00:00"
---

# VelaCFD

## 出来ること

- OpenFOAMケースを読み込み、有限体積CFD計算を行うソルバー。READMEは非圧縮・圧縮性流れ、熱伝達、多相流、燃焼、粒子、メッシュ操作、後処理などの対応機能を列挙している。GPUバックエンドのほか、CUDA不要のOpenMP CPU参照バックエンドも記載。

## 目的・背景

- OpenFOAMのケース形式や後処理との互換性を保ちつつ、メッシュ・場・行列・線形ソルバーをGPUメモリに置いて実行する設計を目指す。対応範囲や速度に関する記述はREADMEでの作者の説明。

## 依存関係

- GPUビルドにはCMake 3.24以降、C++17コンパイラ、CUDA Toolkit 12.x以降が必要。CPU参照ビルドはCUDA不要で、OpenMPバックエンドを使う。

## 実行条件

- Ubuntu向けパッケージ（CPU/GPU）、コンテナ、Windowsビルドの案内がある。GPUビルドの既定ターゲットはA100、RTX 30xx/40xx、H100。詳細な配布・環境条件はREADMEからリンクされたinstall文書を参照。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 既存ビルドでは `vela -case path/to/case` でケースを実行し、`system/controlDict` の `application` からソルバーを選択する。GPUビルドは `cmake -S . -B build -DCMAKE_BUILD_TYPE=Release`、続けて `cmake --build build -j`。CPU参照ビルドは `cmake -S . -B build-cpu -DVELA_ENABLE_CUDA=OFF`、続けて `cmake --build build-cpu -j`。

## 変更履歴

- 2026-12-26: 初回登録
