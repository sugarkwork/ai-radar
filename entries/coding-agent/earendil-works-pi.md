---
name: "Pi"
genre: "coding-agent"
url: "https://github.com/earendil-works/pi"
repo: "earendil-works/pi"
license: "MIT"
stars: 129052
language: "TypeScript"
created: "2025-08-09"
updated: "2026-12-23"
forks: 16773
open_issues: 340
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 231958
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べる多人Webワークスペース、共有セッション、Radius、公測期の無料利用、40以上のモデル、既存サブスクリプション接続、およびAlpha版の状態は、添付READMEでは確認できません。READMEはPiの標準機能として、ファイル・プロセス・ネットワーク・認証情報への制限を行う組み込み権限システムがないと説明しています。投稿の「権限分層」との関係や現在の実装状況は、この資料だけでは確定できません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TiagerBao/status/2135698966142755184"]
fetched_at: "2026-12-24T04:46:28.510035+00:00"
---

# Pi

## 出来ること

- READMEによると、Piは拡張可能なagent harnessです。対話CLI、print/JSONモード、RPC制御、TypeScript SDKから利用でき、extensions、skills、prompt templates、themesでカスタマイズできます。READMEはsub-agentsとplan modeを標準搭載しないとも説明しています。多人Webワークスペースや共有セッションは添付READMEで確認できません。

## 目的・背景

- READMEは、利用者のワークフローにPiを合わせられる最小構成の拡張可能な基盤として説明しています。Piのパッケージ群には、Durable conversation/task/document runtime、agent runtime、coding-agent CLI、複数プロバイダー向けLLM APIなどが含まれます。

## 依存関係

- 通常のnpmインストールではNode.js 22.19以上が必要です。READMEはnpm経由の直接インストールについて、推移的依存関係は固定されないと説明しています。公式インストーラーは依存関係を固定すると記載されています。

## 実行条件

- README記載の対応環境はmacOS、Linux、Windowsで、NixビルドはLinux/macOSのARM64およびx86-64に対応します。利用開始時はプロジェクトディレクトリでpiを起動し、組み込みAIプロバイダーを使うにはPi内で/loginを実行してサブスクリプションまたはAPIキーを接続します。標準状態ではファイル、プロセス、ネットワーク、認証情報へのアクセスを制限する組み込み権限システムはありません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、公式インストーラーを使う場合 `curl -fsSL https://pi.dev/install.sh | sh` を実行し、作業対象ディレクトリで `pi` を起動します。Windows向けにはPowerShellインストーラーも記載されています。npmを使う場合は `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` です。READMEは、強い隔離が必要な場合にコンテナまたはサンドボックスを使う方法も案内しています。

## 変更履歴

- 2026-12-24: 初回登録
