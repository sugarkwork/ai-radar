---
name: "DwarfStar (ds4)"
genre: "model-serving"
url: "https://github.com/antirez/ds4"
flags: ["unverified"]
risk_notes: "READMEではベータ品質とされ、 不安定性や回帰の可能性がある。性能値は作者の報告であり、独立実測は未確認。"
repo: "antirez/ds4"
stars: 25120
forks: 2460
open_issues: 962
size_kb: 62498
language: "C"
created: "2026-05-06"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/GitTrend0x/status/2134808689936674832"]
fetched_at: "2026-12-21T06:05:37.650891+00:00"
---

# DwarfStar (ds4)

## 出来ること

- DeepSeek V4 Flash・PRO、GLM、Mistral、Qwenの指定モデルをローカルで推論する。モデルごとに対応バックエンドが異なる。対話CLI、ネイティブ coding agent、複数セッション対応HTTPサーバーを提供する。プロジェクト指定のGGUFを使用する。

## 目的・背景

- 個人所有可能なMacやGPU搭載機向けに、少数のモデルに最適化した小型のネイティブ推論エンジンを構築する。llama.cppとGGMLの設計や一部コードを参考・利用している。

## 依存関係

- 対象モデル用のプロジェクト配布GGUFが必要。READMEではMetal、CUDA、ROCm向けのビルドを案内している。ds4.cはGGMLにリンクしない。詳細なビルド前提は各プラットフォームガイドを参照。

## 実行条件

- MetalはApple Silicon Mac、CUDAはDGX Sparkや複数GPU構成、ROCmはStrix Haloを対象とする。初回例は96/128GB機でDeepSeek V4 Flash Q2。モデル以外にコンテキストと実行バッファ用メモリも必要。小容量Mac向けにSSDストリーミングを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のMetal向け例。
```sh
git clone https://github.com/antirez/ds4.git
cd ds4
make
./download_model.sh ds4f-q2
./ds4 -p "Explain Redis streams in one paragraph."
```
対話は `./ds4`、エージェントは `./ds4-agent`、サーバーは `./ds4-server --ctx 32768`。CUDA向けは `make cuda-spark` または `make cuda-generic`、Strix Halo向けは `make strix-halo`。

## 変更履歴

- 2026-12-21: 初回登録
