---
name: "Strata-Coder fork: local AI runtime with tiered MoE model support"
genre: "model-serving"
url: "https://github.com/grawnchtoader/strata"
repo: "grawnchtoader/strata"
license: "MIT"
stars: 4
language: "C++"
created: "2026-11-08"
updated: "2026-11-14"
forks: 2
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 31004
archived: false
flags: ["unverified"]
risk_notes: "3段階MoEの性能や記載されたハードウェア別速度はREADME中の作者側の説明・測定値で、独立検証はしていません。モデルの配布先、重み容量、対応環境はREADME記載の特定モデル・構成に関する情報です。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119627298760466799"]
fetched_at: "2026-11-23T01:14:42.578060+00:00"
---

# Strata-Coder fork: local AI runtime with tiered MoE model support

> 出典の確認日時: 2026-11-23 01:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Strataはデスクトップまたはターミナルでローカルモデルを使ったチャット、コード作成、画像利用を提供するとREADMEにあります。このforkは、safetensors形式のMoEモデル向けに3段階のexpert常駐計画と、dr-tritonを使うGPU dequantizationを追加すると説明しています。Strata-Coderの例ではKimi-K3.1-Pro-Coderの起動、単一GPUでのexpert先読み、および複数GPUでの利用方法が示されています。

## 目的・背景

- READMEは「Run powerful AI on your own computer」と掲げ、デスクトップや好みのコーディングツールから利用でき、アカウント不要と説明しています。fork固有の追加機能として、巨大なMoEモデルのexpertをVRAM・RAM・NVMeに分けて扱う構成を記載しています。

## 依存関係

- Strata-Coderの例はPythonモジュール `strata_coder` を使い、GPU向け処理には `dr-triton` を利用するとREADMEにあります。モデル実行例はKimi-K3.1-Pro-Coderのローカルファイルを指定します。

## 実行条件

- READMEのStrata-Coder例はPythonから `python -m strata_coder.serve --model /path/to/Kimi-K3.1-Pro-Coder --port 8080` で起動し、Web GUIまたは `--cli` を使う手順を示しています。必要なGPU・メモリ・ストレージ量など、このforkの例を動かす条件はREADMEの提示範囲だけでは確定できません。README内の一般向けStrata対応ハードウェア一覧は別途記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、Kimi-K3.1-Pro-Coderのモデルディレクトリを用意して `python -m strata_coder.serve --model /path/to/Kimi-K3.1-Pro-Coder --port 8080` を実行します。CLIを使う場合は `--cli` を付けます。

## 変更履歴

- 2026-12-05: 初回登録
