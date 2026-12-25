---
name: "Codex SEO"
genre: "coding-agent"
url: "https://github.com/zhtyyx/codex-seo"
flags: ["unverified"]
risk_notes: "READMEによると、Google APIキーがない場合、Core Web Vitalsは実験的な推定値、インデックス登録状態はページからの推測となる。スクロールやクリックで主要コンテンツを読み込むページでは結果にノイズが生じる可能性がある。全サイト監査は複数の役割を実行するため、単ページ監査よりトークン消費が多い。"
repo: "zhtyyx/codex-seo"
stars: 165
forks: 39
open_issues: 5
size_kb: 8364
language: "Python"
created: "2026-10-27"
updated: "2026-11-09"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 73
commit_cadence: "monthly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123378351846887799"]
fetched_at: "2026-12-25T02:51:59.342060+00:00"
---

# Codex SEO

## 出来ること

- Codex CLIからサイト全体や単一ページのSEO監査を実行する。技術SEO、コンテンツ品質、構造化データ、AI検索への対応、ローカル・EC SEOを分析し、優先順位付きの改善計画をMarkdownで出力する。

## 目的・背景

- Claude Code向けclaude-seoをOpenAI Codex CLI向けに移植したプロジェクト。監査手法・スキル・スクリプトは上流プロジェクトに由来する。READMEでは26のサブスキルと19の専門役割のスクリプトを説明している。

## 依存関係

- skills対応のOpenAI Codex CLI、Python 3.11〜3.14が必要。インストーラーはヘッドレスブラウザーを含む隔離Python環境を作成する。Google API連携や一部の有料サービス拡張は任意。

## 実行条件

- READMEにはbashとWindows PowerShellの導入手順がある。監査対象のページやデータはCodexセッションのOpenAIモデルに送信され、レポートはローカルに保存される。一部の検査はWikipedia、Reddit、Common Crawlなどの公開情報も参照する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、Unix系では `bash codex-seo/install.sh`、Windowsでは `powershell -ExecutionPolicy Bypass -File codex-seo\install.ps1` を実行する。`codex` を起動し、`$seo audit https://example.com` で全サイト監査を開始する。単ページの確認には `$seo page https://example.com/pricing` を使用する。

## 変更履歴

- 2026-12-25: 初回登録
