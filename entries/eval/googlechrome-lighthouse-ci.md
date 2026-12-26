---
name: "Lighthouse CI"
genre: "eval"
url: "https://github.com/GoogleChrome/lighthouse-ci"
repo: "GoogleChrome/lighthouse-ci"
license: "Apache-2.0"
stars: 7202
language: "JavaScript"
created: "2019-04-08"
updated: "2026-12-22"
forks: 745
open_issues: 151
commits_30d: 15
commit_cadence: "weekly"
commits_90d: 79
size_kb: 117519
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/naka_1717/status/2132770141217894790"]
fetched_at: "2026-12-26T12:14:06.046906+00:00"
---

# Lighthouse CI

## 出来ること

- 公式READMEによると、Lighthouseの結果を継続的に実行・保存・取得し、しきい値などに基づいて判定できる。PRごとのレポート、アクセシビリティ・SEO・オフライン対応・性能ベストプラクティスの回帰検出、性能指標やスコアの経時追跡、スクリプトや画像の性能予算、複数回実行によるばらつき低減、サイトの2版間で個別リソースの改善・回帰を比較する機能をREADMEが説明している。

## 目的・背景

- Lighthouseの監査結果をCIで継続的に扱い、変更に伴う性能や品質の回帰を検出・追跡するためのツール群。機能・効果は公式READMEの説明に基づくもので、ここでは独立した実機検証を行っていない。

## 依存関係

- READMEのGitHub Actions例では、Ubuntu runner、Node.js 22、npm、プロジェクトのbuild script、`@lhci/cli@0.18.x`を使用し、`lhci autorun`を実行する。これはREADME掲載例の条件であり、他の構成やプロバイダーの要件はリンク先の公式Getting Started案内を参照。

## 実行条件

- README掲載のGitHub Actions例はpush時に動作するworkflowで、GitHub Actions上のUbuntu runnerとNode.js 22を指定している。READMEは他のCIプロバイダーや構成についてGetting Startedガイドを案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの例では、リポジトリに`.github/workflows/ci.yml`を作成し、GitHub Actionsでcheckout、Node.js 22の設定、依存関係と`@lhci/cli@0.18.x`のインストール、`npm run build`、`lhci autorun`の順に実行する。READMEはより詳しい手順と他プロバイダーの設定をGetting Startedガイドに案内している。

## 変更履歴

- 2026-12-26: 初回登録
