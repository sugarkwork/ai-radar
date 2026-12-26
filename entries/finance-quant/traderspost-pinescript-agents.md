---
name: "Pine Script Development Assistant for Claude Code"
genre: "finance-quant"
url: "https://github.com/TradersPost/pinescript-agents"
flags: ["unverified"]
risk_notes: "動画からの戦略抽出、デバッグ、性能改善、バックテスト機能の実用性や結果は独立検証されていない。READMEはMIT Licenseと記載する一方、取得済みのリポジトリメタデータではライセンスがunknown。ライセンス条件は確定できない。 GitHub APIでライセンスを確認できていません。"
repo: "TradersPost/pinescript-agents"
stars: 266
forks: 80
open_issues: 2
size_kb: 2450
language: "Python"
created: "2025-08-14"
updated: "2026-07-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/_zheergen/status/2136779556925391289"]
fetched_at: "2026-12-26T18:32:56.431066+00:00"
---

# Pine Script Development Assistant for Claude Code

## 出来ること

- READMEによると、Claude CodeのSkillsを使ってPine Script v6の指標・ストラテジー作成、YouTube動画の分析、コードのデバッグ、バックテスト向け実装、最適化を支援する。RSIダイバージェンス、VWAP、サポート・レジスタンス、ブレイクアウト、平均回帰などのテンプレートも案内されている。機能の実用性や出力品質は独立検証されていない。

## 目的・背景

- READMEは、自然言語の依頼に応じて専門Skillsを自動で使い分け、TradingView向けスクリプトの作成・修正を支援する開発環境として説明している。

## 依存関係

- READMEの手順では、YouTube動画分析用に `requirements.txt` の依存関係をインストールする。Whisperフォールバックで音声処理を使う場合はFFmpegが任意で必要とされる。Claude CodeまたはClaude拡張機能を使う手順が示されている。

## 実行条件

- README記載の手順は、リポジトリをcloneし、必要な依存関係を導入して、Claude CodeまたはClaude拡張機能でプロジェクトを開く構成。対応OSや各依存関係のバージョン要件は、添付READMEの該当記載からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、リポジトリをcloneしてディレクトリへ移動し、YouTube動画分析を使う場合は `pip install -r requirements.txt` を実行する。Claude CodeまたはClaude拡張機能で開き、Claudeのチャットで `start` と入力する。動画分析は `Analyze this video: https://youtube.com/watch?v=...` のように依頼する例がある。

## 変更履歴

- 2026-12-26: 初回登録
