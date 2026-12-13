---
name: "MLX"
genre: "other"
url: "https://github.com/ml-explore/mlx"
repo: "ml-explore/mlx"
license: "MIT"
stars: 29486
language: "C++"
created: "2023-11-28"
updated: "2026-12-12"
forks: 2538
open_issues: 104
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 72552
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/hey_SpencerAI/status/2120249184079208732"]
fetched_at: "2026-12-13T03:42:16.516017+00:00"
---

# MLX

## 出来ること

- Apple silicon向けの機械学習用配列フレームワークです。READMEではPython APIのほか、C++、C、Swift API、関数変換、自動微分、自動ベクトル化、遅延計算、動的な計算グラフ、CPU/GPUでの実行、共有メモリを使ったデバイス間の配列利用を挙げています。関連例としてTransformer言語モデルの学習、LLaMAによるテキスト生成とLoRAファインチューニング、Stable Diffusionによる画像生成、Whisperによる音声認識を紹介しています。

## 目的・背景

- 機械学習研究者がモデルを効率よく学習・展開し、新しいアイデアを素早く試せるよう、使いやすさと拡張のしやすさを意図して設計されています。

## 依存関係

- READMEにはPythonパッケージのインストール方法が記載されていますが、個別の依存パッケージ一覧は示されていません。

## 実行条件

- READMEの記載では、macOSではpip install mlx、LinuxではCUDAバックエンドにpip install mlx[cuda]、CPU専用パッケージにpip install mlx[cpu]を使います。対応する具体的なOSバージョンやハードウェア要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- macOSでは pip install mlx、LinuxでCUDAバックエンドを使う場合は pip install mlx[cuda]、CPU専用Linuxパッケージの場合は pip install mlx[cpu] を実行します。クイックスタートガイドはREADMEからリンクされています。

## 変更履歴

- 2026-12-13: 初回登録
