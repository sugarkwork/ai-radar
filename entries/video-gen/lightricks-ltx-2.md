---
name: "LTX-2"
genre: "video-gen"
url: "https://github.com/Lightricks/LTX-2"
repo: "Lightricks/LTX-2"
license: "Apache-2.0"
stars: 10740
language: "Python"
created: "2026-01-03"
updated: "2026-11-24"
forks: 1734
open_issues: 30
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 12
size_kb: 2691
archived: false
flags: ["unverified"]
risk_notes: "README記載の手順と機能説明は独立に実行・検証していない。モデル重みにはコードとは別のライセンスが適用される。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Yarad_ai/status/2134753942672134287"]
fetched_at: "2026-12-21T03:45:13.389560+00:00"
---

# LTX-2

## 出来ること

- 公式READMEはLTX-2を、音声と映像を同期して生成するDiTベースの動画生成モデルと説明している。DistilledPipelineのQuick Startはテキストから音声付き動画を生成する手順を示す。これらはREADMEの説明であり、独立した性能評価ではない。

## 目的・背景

- 動画生成のコードと複数の生成パイプラインを提供するGitHubリポジトリ。READMEでは、まずDistilledPipelineを使う手順と、より高品質だが時間・VRAMを多く使うとしているDFRの手順を案内している。

## 依存関係

- READMEのQuick Startは`uv sync --extra natten`で依存関係を導入する。`natten`はLinux + CUDA向けで、Windows/macOSでは自動的に省略され、Tritonまたはeager実装にフォールバックするとREADMEに記載。モデル取得にはHugging Face CLIを使う。

## 実行条件

- READMEのQuick Startはリポジトリをcloneし、Hugging FaceからLTX-2.5のモデルファイルを取得して実行する。記載のダウンロード対象は約66 GiB。モデルの利用にはモデル側のライセンスが適用され、コードのApache License 2.0とは別。401/403の場合はHugging Faceでモデル規約への同意とReadトークンでのログインが必要とREADMEにある。GPUメモリが制約になる場合の選択肢として`--quantization fp8-cast --offload {cpu, disk}`が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/Lightricks/LTX-2.git`で取得して`cd LTX-2`、`uv sync --extra natten`を実行。Hugging Face CLIでREADMEに列挙されたLTX-2.5のtransformer、text encoder、video/audio VAE、spatial upsamplerを`models/ltx-2.5`へ取得し、その後`uv run python -m ltx_pipelines.distilled`に各モデルのパス、`--num-frames 121`、`--seed 42`、`--output-path output.mp4`、`--prompt`を指定する。READMEはこの手順の必要容量を約66 GiBとし、生成コマンド例を掲載している。

## 変更履歴

- 2026-12-21: 初回登録
