---
name: "NOFX"
genre: "finance-quant"
url: "https://github.com/NoFxAiOS/nofx"
repo: "NoFxAiOS/nofx"
license: "AGPL-3.0"
stars: 13389
language: "Go"
created: "2025-10-28"
updated: "2026-11-04"
forks: 3073
open_issues: 522
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 55
size_kb: 72072
archived: false
flags: ["unverified"]
risk_notes: "取引判断の有効性や収益性は確認していない。Autopilotは稼働中に注文を出せる。利用にはモデル・取引所アカウントの設定が必要で、Claw402利用時はAI手数料ウォレットへのBase上USDC入金が必要とREADMEに記載されている。"
type: "repo"
added: "2026-12-06"
first_seen: "2026-12-06"
sources: ["https://x.com/dextune/status/2120803800722387049"]
fetched_at: "2026-12-06T09:45:03.771092+00:00"
---

# NOFX

## 出来ること

- NOFXはローカルで動かすオープンソースの取引システム。READMEによると、Frontierでは市場を選び、成行・指値・ラダー・TWAPのプランを比較し、注文内容を確認して明示的に承認する。プラン生成だけでは注文は送信されない。Autopilotはモデル、取引所アカウント、戦略を設定して継続実行でき、稼働中に注文を出す。Dashboardではポジション、パフォーマンス、判断履歴を確認できる。

## 目的・背景

- READMEは、AIを使った取引プランの確認・承認と、設定した戦略の継続実行を行う、利用者自身のマシンで動く取引システムとして説明している。これはREADMEに記載された機能説明であり、取引上の有効性や収益性を独立に確認したものではない。

## 依存関係

- READMEのローカル導入手順ではDockerとComposeが必要。ソースからビルドする場合はGitも必要。モデルと取引所アカウントを設定して利用する。Claw402を使う場合はAI手数料ウォレットを作成またはインポートし、Base上のUSDCで入金する。

## 実行条件

- READMEではLinux/macOS向けにDockerとComposeを起動後、インストーラーを実行する手順を案内している。WindowsではDocker DesktopとWSL2などのBash環境を使用する。対応取引所としてBinance USDT perpetuals、Hyperliquid、OKX、Bitgetを記載。取引には対応する取引所アカウントが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 日本語READMEへのリンクはある。モデル機能の日本語入出力対応はREADME抜粋から確認できない。（出典: https://github.com/NoFxAiOS/nofx）

## 最短手順

- README記載のLinux/macOS向け手順：DockerとComposeをインストールして起動し、`curl -fsSL https://raw.githubusercontent.com/NoFxAiOS/nofx/main/install.sh | bash` を実行する。起動したローカルインスタンスにサインインし、Configでモデルを設定、取引所アカウントを追加して、Frontierで取引所・口座・市場を選びプランを生成する。注文は内容を確認して明示的に承認する。Autopilotは別途設定・開始する。

## 変更履歴

- 2026-12-06: 初回登録
