---
name: "Paid Ads (formerly Claude Ads)"
genre: "agent-framework"
url: "https://github.com/AgriciDaniel/claude-ads"
repo: "AgriciDaniel/claude-ads"
license: "MIT"
stars: 11978
language: "Python"
created: "2026-02-11"
updated: "2026-12-13"
forks: 1713
open_issues: 3
commits_30d: 33
commit_cadence: "daily"
commits_90d: 58
size_kb: 7146
archived: false
flags: ["unverified"]
risk_notes: "README抜粋から個別の依存パッケージ一覧と、各ホストでの実用性・再現性は確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RealMarvelX/status/2135465994684624936"]
fetched_at: "2026-12-23T03:40:48.794068+00:00"
---

# Paid Ads (formerly Claude Ads)

## 出来ること

- 公式READMEによると、Google Ads・Meta AdsのCSVやGAQL JSONなどを使って監査を行い、証拠付きの診断結果を出す。ほかに広告費計算、予算計画、広告案の作成、画像生成、実験設計、レポート出力などを案内している。対応プラットフォームは12種類と記載され、ヘルススコア機能の有効範囲はGoogle Ads・Meta Adsに限られる。これらはREADMEに記載された機能説明であり、独立した動作確認ではない。

## 目的・背景

- READMEは、広告アカウントのエクスポートデータを使い、無駄な支出・予算・MERなどを診断する広告運用向けプラグインとして説明している。ライブアカウントの変更は、明示的な承認、差分プレビュー、ロールバック確認なしには行わない設計だと作者は説明している。

## 依存関係

- READMEのTier 1には、Pythonヘルパー、ハッシュ固定の`.venv`、`claude-ads-core` CLIが含まれるとある。claude.ai向けSkill ZIPはMarkdownのみで、`--no-deps`利用時も制限付きの実行方法が説明されている。個別の依存パッケージ一覧は提示されたREADME抜粋では確認できない。

## 実行条件

- README記載では、Claude Code、Codex、standalone CLI、claude.aiのSkill ZIPアップロードに対応する。Tier 1はCLIベースの決定的ツールを含み、Tier 2のclaude.ai Skill ZIPはMarkdownのみ。claude.aiでは25行以下のインライン計算、またはフルリリースアーカイブ内の`diagnose_portable.py`をCode Executionにアップロードする方法が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのClaude Code向け手順：`/plugin install paid-ads --marketplace agricidaniel/claude-ads`で導入し、`/paid-ads:ads setup`で事業モデル、目標、主要コンバージョン、月間広告費、利用プラットフォーム、承認ルールを設定する。APIキーやトークンは貼り付けない。日付範囲・通貨・タイムゾーン付きのGoogle AdsまたはMeta Ads CSV、GAQL JSONなどを用意し、`/paid-ads:ads audit google`（または`meta`、`all`）を実行する。レポートは`/paid-ads:ads report`で出力できる。standaloneではコマンドの接頭辞を`/ads`にする。

## 変更履歴

- 2026-12-23: 初回登録
