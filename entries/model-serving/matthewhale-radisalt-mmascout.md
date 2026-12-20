---
name: "RadiSalt-MMAScout"
genre: "model-serving"
url: "https://github.com/matthewhale/RadiSalt-MMAScout"
flags: ["unverified"]
risk_notes: "307–355 tok/s、672.6 tok/s、AIME 29/30 はREADMEの作者報告。独立した測定結果は未確認。元投稿の8エージェントという条件に対し、取得範囲ではREADMEは「8-bot race」と記載しており、同一条件かは不明。ライセンスは取得範囲からリポジトリ全体について確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "matthewhale/RadiSalt-MMAScout"
stars: 1
forks: 0
open_issues: 0
size_kb: 86845
language: "C++"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 14
commits_90d: 14
commit_cadence: "weekly"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/crazyMLguy/status/2134759430227214370"]
fetched_at: "2026-12-20T23:30:44.369072+00:00"
---

# RadiSalt-MMAScout

## 出来ること

- CUDA と AMD HIP の MoE 推論エンジンを C++20 の radisalt と Web コンソールで統合する。作者によると、NVIDIA 側では VRAM・固定ホスト RAM・NVMe に専門家重みを配置し、共有 KV キャッシュを利用する。

## 目的・背景

- 限られた GPU メモリで MoE モデルを動かすため、頻繁に使う重みを GPU に置き、使用頻度の低い重みを RAM や NVMe から取得する設計。速度と精度の改善幅は作者の報告による。

## 依存関係

- C++20、NVIDIA CUDA または AMD HIP の各エンジンを使用。README は NVIDIA 側の DirectIO と CUDA 固定ホストメモリを説明している。ツールチェーンの必須バージョンは取得範囲では不明。

## 実行条件

- README は RTX 5060 Ti 16 GB と RAM 64 GB を速度報告の条件として挙げる。AMD 側では Strix Halo 128 GB 統合メモリを記載。RTX 3060 と GTX 1080 Ti 向けの PowerShell スクリプトも案内している。OS の全対応範囲は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- NVIDIA 向けの README 記載設定は KV キャッシュに `--kv nvfp4`、NVMe 読み出しに `--ple-io direct`。必要に応じて `--ram-reserve-mib` で RAM の設定を調整する。取得されたREADME範囲には完全なビルド・起動コマンドがないため、実行順序は確定できない。

## 変更履歴

- 2026-12-20: 初回登録
