---
name: "Kevin on Kria"
genre: "other"
url: "https://github.com/MichaelAyles/kev-gpt"
repo: "MichaelAyles/kev-gpt"
license: "MIT"
stars: 64
language: "SystemVerilog"
created: "2026-05-31"
updated: "2026-11-12"
forks: 12
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 9439
archived: false
flags: ["unverified"]
risk_notes: "READMEはFPGA上の速度や検証結果を実測済みと主張していますが、この審査では独立に再現していません。投稿の「$250」という価格はREADMEで確認できません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/crazyMLguy/status/2136693767424123333"]
fetched_at: "2026-12-26T14:43:27.248661+00:00"
---

# Kevin on Kria

## 出来ること

- KV260のFPGA fabric内で動作する小型GPTのRTLと、学習・サンプリング・INT4 QAT用コード、整数参照実装、RTL検証ハーネスを提供。READMEは、重みをオンチップメモリに置き、トークン処理中のDRAMアクセスをなくす構成を説明しています。

## 目的・背景

- READMEによると、KV260ではArmコアとFPGA fabricがDDR4を共有し、単一ストリーム推論はメモリ帯域に制約されるため、モデル全体をオンチップメモリに収める設計を採用。電報調の出力に学習させ、モデルとKV cacheを小さくする方針も説明されています。

## 依存関係

- READMEの基本セットアップはPython仮想環境、requirements.txt、spaCyのen_core_web_smモデルを使用。Tier 2のRTL検証にはiverilogが必要です。INT4 QATはBrevitasを追加インストールする任意手順として記載されています。

## 実行条件

- READMEではTier 1のデータ処理・学習はCPUまたはGPU、Tier 2のbit-exact検証はFPGAなしで実行可能と説明。Tier 3の合成・実装・bitstream作成・実機クロック測定にはKria KV260とVivado 2025.2が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の初期設定後、`python -m keviniser.harness samples/canonical.txt`でサンプルを処理できます。RTL検証はiverilogを用意し、例として`python -m fabric.stage3.run_gelu`を実行します。学習例は`python -m model.train --max-iters 4000`、生成例は`python -m model.sample data/ckpt.pt --prompt "once upon time"`です。

## 変更履歴

- 2026-12-26: 初回登録
