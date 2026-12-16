---
name: "SafeLine"
genre: "other"
url: "https://github.com/chaitin/SafeLine"
repo: "chaitin/SafeLine"
license: "GPL-3.0"
language: "Go"
created: "2023-04-12"
updated: "2026-11-23"
forks: 1651
open_issues: 58
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 28
size_kb: 80160
archived: false
flags: ["unverified"]
risk_notes: "READMEはインストール・設定手順を別の公式ガイドに案内しており、この資料だけでは具体的な導入条件を確認できない。効果評価の数値や導入規模はREADME上の作者側記載で、独立検証は未確認。"
stars: 23631
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/bkdgiffug/status/2121694154690289991"]
fetched_at: "2026-12-16T05:40:39.547872+00:00"
---

# SafeLine

## 出来ること

- 公式READMEはSafeLineをセルフホスト型のWebアプリケーションファイアウォール（WAF）と説明している。Webアプリの前段にリバースプロキシとして置き、HTTP/S通信をフィルタリング、監視、遮断する設計。READMEではSQLインジェクション、XSS、コード注入、ブルートフォース、HTTPフラッド、ボット悪用などへの防御、レート制限、ボットチャレンジ、認証チャレンジ、HTML/JavaScriptの動的保護を機能として列挙している。これらは作者の説明であり、個別環境での効果を示すものではない。

## 目的・背景

- Webアプリとインターネットの間にWAFを置いて通信を制御し、Webアプリを攻撃や悪用から保護する目的のプロジェクト。

## 依存関係

- 添付のREADMEには依存関係の具体的な記載なし。

## 実行条件

- セルフホスト型。READMEはインストール方法を公式Install Guide、Webアプリ保護の設定を公式Configurationへ案内しているが、添付資料には対応OS・ハードウェア要件・具体的な依存条件の記載なし。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEは導入手順として公式Install Guide（https://docs.waf.chaitin.com/en/GetStarted/Deploy）を、Webアプリ保護の設定として公式Configuration（https://docs.waf.chaitin.com/en/GetStarted/AddApplication）を案内している。手順の詳細は添付READMEでは確認できない。

## 変更履歴

- 2026-12-16: 初回登録
