---
name: "Magenta RealTime"
genre: "other"
url: "https://github.com/magenta/magenta-realtime"
repo: "magenta/magenta-realtime"
license: "Apache-2.0"
stars: 2284
language: "Python"
created: "2025-06-12"
updated: "2026-12-18"
forks: 263
open_issues: 51
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 17856
archived: false
flags: ["unverified"]
risk_notes: "モデル重みはコードと別ライセンス（CC BY 4.0）で、利用条件の詳細はREADMEが案内する各モデルカードで確認が必要。README記載のリアルタイム対応機種・性能は独立実測ではない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/RealMarvelX/status/2135795452389802279"]
fetched_at: "2026-12-24T18:25:21.269489+00:00"
---

# Magenta RealTime

## 出来ること

- MRT2はテキスト、音声プロンプト、MIDIで制御する音楽生成、MRT3は入力トラックに伴奏を生成する音声間モデル。Python推論ライブラリ（JAX / MLX）、Apple Silicon向けC++推論エンジン、サンプルアプリを提供する。DAWプラグインやアプリへの組み込みにも利用できる。

## 目的・背景

- オープンウェイトのリアルタイム音楽生成モデルを推論・アプリ組み込みに使うためのプロジェクト。READMEはMRT2とMRT3を案内し、旧v1のコードとモデルは`v1_legacy`ブランチに移動したとしている。

## 依存関係

- Python推論ではJAXまたはMLXバックエンドを使用する。READMEのApple Silicon向け例はPython 3.12の仮想環境と`magenta-rt[mlx]`を使用し、モデル実行に必要なリソースとモデルを別途初期化・ダウンロードする。C++アプリ開発例ではcmakeを使用する。

## 実行条件

- READMEによると、リアルタイムストリーミングにはApple Siliconが必要。mrt2_small（230M）はApple Siliconでリアルタイム動作、mrt2_base（2.4B）とmrt3_base（2.3B）はPro/Maxチップが必要と記載されている。オフライン推論はApple Silicon MacまたはNVIDIA GPUで可能とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Apple SiliconではPython 3.12の仮想環境を作成し、`uv pip install "magenta-rt[mlx]"`を実行。`mrt models init`と`mrt models download`でリソースとモデルを用意し、例として`mrt mlx generate --prompt "disco funk" --duration 4.0 --model=mrt2_base`で生成する。MRT3の音声間生成は`mrt models init --a2a`、`mrt models download mrt3_base --a2a`の後、`mrt mlx generate --model=mrt3_base --input-audio song.wav --prompt "flute" --role bass -o out.wav`を実行する。

## 変更履歴

- 2026-12-24: 初回登録
