---
name: "Tsuki"
genre: "agent-framework"
url: "https://github.com/raspy135/Tsuki"
repo: "raspy135/Tsuki"
license: "unknown"
stars: 152
language: "Rust"
created: "2026-12-10"
updated: "2026-12-18"
forks: 18
open_issues: 4
commits_30d: 46
commit_cadence: "daily"
commits_90d: 46
size_kb: 1851
archived: false
flags: ["unverified"]
risk_notes: "READMEの実機検証報告は作者による記載で、独立実測ではない。README記載ではQwen4-35B-A3Bが対応モデル、Inkling-2-Miniは非公式・実験的。NVIDIA GPU 16 GB以上・CUDAが対応条件で、AMD/ROCmおよび16 GB未満は非対応。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/rootport/status/2131276861456228528"]
fetched_at: "2026-12-27T19:49:46.382571+00:00"
---

# Tsuki

## 出来ること

- SmallTideと組み合わせて、日中の会話、ツール実行、修正、利用者からの訂正を使った継続的な強化学習・自己蒸留を行い、重みオーバーレイを作成するRust製エンジン。READMEはQwen4-35B-A3Bを対応モデルとして挙げ、Inkling-2-Miniを非公式・実験的と説明している。機能・性能の説明およびベンチマーク値はREADMEに記された作者の報告。

## 目的・背景

- READMEは、SmallTideで配信するモデルを同じGPUで夜間に学習させる用途を説明している。空きVRAMにモデル全体が収まらない場合はSmallTideサーバーを停止してdreamを実行し、その後サーバーを再起動する仕組みを記載。停止中はチャットを利用できず、プロキシがdream中である旨を返すとされる。

## 依存関係

- RustツールチェーンとNVIDIA CUDA Toolkit（nvcc）を使ったビルド、またはREADMEが案内するビルド済みrelease zipを利用する。dreamはSmallTideのCUDAバックエンドを必要とする。

## 実行条件

- README記載の対応環境はCUDA対応のNVIDIA GPU、VRAM 16 GB以上、WindowsまたはLinux（x86_64/ARM64）。RTX 50/40/30シリーズ、RTX Aシリーズ、A100、DGX Spark GB10などを列挙。AMD/ROCmと16 GB未満のNVIDIAカードは非対応。RAMについては、16 GB GPU利用時に32 GB以上を計画するようREADMEが案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEにある同一GPU運用の手順概要：`tsuki dream`または夜間の`tsuki sleep`を実行する。空きVRAMにモデル全体が収まればサーバーと並行してdreamを動かし、収まらなければSmallTideサーバーを停止してdreamを実行し、完了後に元のコマンドラインで再起動する。VRAM上限は`--vram-limit-mb <N>`、サーバーを停止しない設定は`--keep-server`、サーバーを参照しない設定は`--server none`。具体的な値や挙動はREADME記載。

## 変更履歴

- 2026-12-27: 初回登録
