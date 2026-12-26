---
name: "SLIM-ARC"
genre: "model-serving"
url: "https://github.com/Nexa-Language/SLIM-ARC"
flags: ["unverified"]
risk_notes: "性能値はリポジトリ作者がREADMEで報告したもの。READMEは同一モデル、prompt、pp/tg、キャッシュ状態、資源制約での再現が必要と説明しているが、ここではリンク先の実験記録や実機動作を独立確認していない。投稿の「48.41GBモデル」の容量はREADMEの該当箇所で確認できない。"
repo: "Nexa-Language/SLIM-ARC"
stars: 24
forks: 8
open_issues: 0
size_kb: 298141
language: "Python"
created: "2026-06-21"
updated: "2026-08-22"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136695633331568980"]
fetched_at: "2026-12-26T14:34:16.118564+00:00"
---

# SLIM-ARC

## 出来ること

- メモリ制約のある端末でMoE大規模言語モデルを推論するためのランタイム。READMEはmmapによるオンデマンド読み込み、段階に応じたページアクセス、MoE専門家の予測・回収、圧力を考慮した常駐管理、重みとKV cacheの資源予算調整を説明している。

## 目的・背景

- 中山大学の2026年全国大学生計算機システム能力コンテスト・OS設計部門の作品として開発。物理メモリより大きなMoEモデルを複数の端末で実行できるよう、ページキャッシュや専門家、KV cacheの限られたメモリ利用を調整する。

## 依存関係

- 開発依存としてGit、CMake、C++17コンパイラ、Python 3.10以降、uvをREADMEに記載。bootstrapはllama.cppを指定コミットで取得し、SLIM-ARCのパッチを適用する。

## 実行条件

- READMEはx86、RK3588、Raspberry Pi、macOSなどでの実行を説明。例として、RK3588の3 GiB cgroup・swapなしでQwen3-Next-80B-A3B Q4_K_Mのdecode 0.70→2.21 token/s、Mac/Colimaの2 GiB・4 vCPU・swapなしで同モデルのprefill 3.908、decode 0.709 token/sを作者が報告している。環境やキャッシュ状態の異なる結果を単一の加速率として比較できないとREADMEに注記がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の開発開始手順は、リポジトリをcloneしてディレクトリへ移動し、`make bootstrap`、`make build`、`make test`を実行する。bootstrapはモデルをダウンロードしない。モデル準備やメモリ制約付き実験の詳細はREADMEが案内するGetting StartedおよびModel Artifactsを参照。

## 変更履歴

- 2026-12-26: 初回登録
