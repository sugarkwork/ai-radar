---
name: "NeonSilicon"
genre: "other"
url: "https://github.com/DaRealNeonCoder/NeonSilicon"
flags: ["unverified"]
risk_notes: "投稿にある約9,931 tok/s、約80,000 tok/s、80× RMSNorm、100% MoE routing agreementの各数値は、確認したREADMEでは裏付けられません。投稿者は5nmのシミュレーションによる性能予測で、製造済みシリコンのベンチマークではないと説明しています。ライセンスはGitHubの取得済みメタデータで不明です。 GitHub APIでライセンスを確認できていません。"
repo: "DaRealNeonCoder/NeonSilicon"
stars: 37
forks: 4
open_issues: 0
size_kb: 1529
language: "Python"
created: "2026-12-01"
updated: "2026-12-23"
archived: false
license: "unknown"
commits_30d: 79
commits_90d: 79
commit_cadence: "daily"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/crazyMLguy/status/2135880833831706956"]
fetched_at: "2026-12-24T02:24:12.723866+00:00"
---

# NeonSilicon

## 出来ること

- READMEによると、GPT-OSSアーキテクチャ向けのハードウェアアクセラレータをSystemVerilogで実装し、ゴールデンモデルとのビット単位比較、形式検証、FPGAの合成・配置配線、ASICレイアウトを扱います。オフラインのParetoレポートで、固定ストリーム数における投影スループットとコストを比較できます。

## 目的・背景

- READMEは、無料のオープンソースツールのみを使い、HLSやベンダーIPを使わずに各ブロックを実装する方針を掲げています。READMEが報告するシミュレーション、形式検証、レイアウト等の結果はプロジェクト側の記載であり、ここでは独立に再測定していません。

## 依存関係

- README記載のツールチェーンはOSS CAD Suite（Yosys、nextpnr、Verilator、Icarus、SymbiYosysとソルバー）およびcocotb・pytestを含むPython環境です。ASICフローにはLibreLane 3.0.17をNix経由で導入し、初回にPDKを取得すると説明されています。

## 実行条件

- READMEの手順はWSL Ubuntu 24.04を前提としています。ASICフローについては、LibreLane環境とPDKの導入が必要で、READMEではPDKが約2.2 GB、Nix側のツールが約5 GBと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本手順は、WSL内で`source env.sh`を実行し、`make lint`、`make test`、`make formal`、`make synth`、`make fpga`の必要なターゲットを実行することです。全体を実行する例として`make all`も掲載されています。ASICフローは`asic/librelane.sh <command>`を使い、例として`make asic`が示されています。

## 変更履歴

- 2026-12-24: 初回登録
