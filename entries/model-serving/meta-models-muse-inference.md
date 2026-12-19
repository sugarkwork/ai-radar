---
name: "muse-inference"
genre: "model-serving"
url: "https://github.com/meta-models/muse-inference"
repo: "meta-models/muse-inference"
license: "Apache-2.0"
stars: 196
language: "Python"
created: "2026-12-08"
updated: "2026-12-19"
forks: 12
open_issues: 22
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 84155
archived: false
flags: ["unverified"]
risk_notes: "投稿者が推奨するDFlash-2との組み合わせ、および長いコンテキストでの速度向上は、添付READMEではバージョンや効果を確認できない。"
type: "repo"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/gosrum/status/2134290920136913005"]
fetched_at: "2026-12-19T16:15:36.773512+00:00"
---

# muse-inference

## 出来ること

- MetaのMuseモデル（READMEではMuse Glimmer 1.5 30Bを例示）をローカルで実行し、コマンドライン、Python、HTTP API、対応するコーディングエージェントやWeb UIから利用できる。画像対応はモデルやチェックポイントのvariantに依存する。

## 目的・背景

- ローカル環境でMuseモデルを推論するためのソフトウェア。READMEはローカル推論にAPIキーは不要としている。投稿者はMuse Glimmer 1.5の推論速度に不満がある場合にmuse-inferenceとDFlash-2を試すよう勧め、特に長大コンテキストでデコードが速くなると述べているが、これは投稿者の主張であり独立測定ではない。

## 依存関係

- READMEのQuickstartではuvを使ったPython仮想環境の作成とPyPIからのインストールを案内している。利用するOS・GPUに応じてCUDAまたはROCmの条件がある。

## 実行条件

- README記載の条件はPython 3.11以上、Apple silicon上のmacOS 26.2以上、またはNVIDIA GPU搭載Linux、またはROCm 10.0に対応するAMD GPU搭載Linux。CUDAの場合はx86-64 Linux、glibc 2.34以上、CUDA 13.2対応NVIDIAドライバーが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvで環境を用意し、対応環境では `uv pip install muse-inference` を実行する。次に `muse-inference pull glimmer_1_5`、`muse-inference serve` の順に実行する。READMEはApple siliconとCUDAの標準チェックポイントをテキスト専用としており、画像を使う場合は環境に合うvision variantをpullする手順を示している。

## 変更履歴

- 2026-12-19: 初回登録
