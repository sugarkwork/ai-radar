---
name: "dr-triton"
genre: "model-serving"
url: "https://github.com/grawnchtoader/dr-triton"
repo: "grawnchtoader/dr-triton"
license: "unknown"
stars: 3
language: "Python"
created: "2026-11-03"
updated: "2026-11-14"
forks: 0
open_issues: 0
commits_30d: 8
commit_cadence: "weekly"
commits_90d: 8
size_kb: 229
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・性能は配布者の説明で、独立検証はしていません。ライセンスはGitHub API上で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2119627298760466799"]
fetched_at: "2026-11-23T01:14:51.058529+00:00"
---

# dr-triton

> 出典の確認日時: 2026-11-23 01:14 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 配布者は、Triton/PyTorchの実行時量子化解除カーネルと、GPU VRAM・システムRAM・NVMe mmapを使う3階層MoEローダーを提供すると説明しています。READMEには組み込みWeb GUI・モニターダッシュボード・OpenAI APIサーバー、対話CLI、Python APIが記載されています。

## 目的・背景

- READMEでは、Grawnch/Kimi-K3.1-Pro-Coder向けのローダーとして紹介されています。strataと併用し、RouterLookaheadによる先読みを含めてエキスパートをGPU VRAM、システムRAM、NVMe mmapに配置する構成が説明されています。

## 依存関係

- READMEはTriton、PyTorch、strataとの連携を挙げています。インストール手順はリポジトリをcloneして `pip install -e .` を実行します。追加の依存パッケージ一覧はREADME抜粋にありません。

## 実行条件

- READMEの例ではPython、CUDAデバイス、モデルのローカルパスを指定します。マルチGPU例ではGPUのcompute capability、VRAM、ホストRAMを自動検出すると説明されています。Tesla V100などsm_80未満ではFP16とFP32累積へフォールバックするとの記載があります。実際の必要メモリ量や対応環境はREADMEだけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone https://github.com/grawnchtoader/dr-triton.git`、`cd dr-triton`、`pip install -e .` の後、`python -m dr_triton.serve --model /path/to/Kimi-K3.1-Pro-Coder --port 8080` で起動するものです。対話CLIは `python -m dr_triton.serve --model /path/to/Kimi-K3.1-Pro-Coder --cli` です。

## 変更履歴

- 2026-12-05: 初回登録
