---
name: "Ethical Genealogy Agent Kit"
genre: "agent-framework"
url: "https://github.com/starl3xx/ethical-genealogy-agent-kit"
repo: "starl3xx/ethical-genealogy-agent-kit"
license: "MIT"
stars: 103
language: "Python"
created: "2026-12-28"
updated: "2027-01-02"
forks: 7
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 16925
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2139210181976244393"]
fetched_at: "2027-01-02T06:16:11.542390+00:00"
---

# Ethical Genealogy Agent Kit

## 出来ること

- READMEでは、家族史調査向けに複数のAIエージェントを調整するCLI、ローカル作業デスクとMCPサーバー、地域別スキル、倫理的なアーカイブ調査手順を提供すると説明している。調整機能には作業行の予約、出典・スキャンIDの予約、サイトごとの順番管理、検索・ページ記録、手書き文字の不確実箇所を人が確認するキューなどが含まれる。

## 目的・背景

- READMEによると、祖先情報の捏造、調査ブランチ間の衝突、生存する親族のデータ漏えい、アーカイブ利用規約違反を避けながら、複数のAI研究エージェントで家族史調査を行うためのキット。

## 依存関係

- READMEは依存関係なしと記載。Python 3.10以降が必要と記載されている。

## 実行条件

- READMEが挙げる利用エージェントはClaude Code、Codex、Gemini、Grok Bot、Grok Build、Hermesなど。Claude Codeではプラグイン導入手順、それ以外ではGit clone後にセットアップ画面を開く手順が示されている。アーカイブ検索の一部はAPIキーなしで利用可能とREADMEに記載され、追加検索にキーが必要なアーカイブもある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 他のエージェントで使う場合、家族調査フォルダーの隣で `git clone https://github.com/starl3xx/ethical-genealogy-agent-kit.git` を実行し、調査フォルダーから `python3 ../ethical-genealogy-agent-kit/tools/setup.py open` を実行する。READMEではセットアップ画面で家族が暮らした地域を選び、利用可能な機能や追加のアーカイブキー取得手順を確認する流れを案内している。

## 変更履歴

- 2027-01-02: 初回登録
