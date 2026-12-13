---
name: "Navop"
genre: "other"
url: "https://github.com/feigeCode/navop"
repo: "feigeCode/navop"
license: "unknown"
stars: 2407
language: "Rust"
created: "2026-07-10"
updated: "2026-12-13"
forks: 247
open_issues: 56
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 102466
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンス表示は Apache-2.0 と追加条項の併記です。提供されたREADME本文では追加条項の内容を確認できないため、利用条件の詳細は不明です。機能の実用性・再現性は独立確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/ruyi3699/status/2121489556625363444"]
fetched_at: "2026-12-13T22:28:21.007765+00:00"
---

# Navop

## 出来ること

- 公式READMEは、データベース、Redis、MongoDB、SSH・ターミナル、ファイル転送、リモートデスクトップ、AI・自動化を一つのデスクトップ作業環境にまとめると説明しています。SQL生成・分析、ターミナル支援も機能として挙げています。投稿にあるサーバー監視については、提供されたREADME本文で明確な記載を確認できません。

## 目的・背景

- READMEは、データベースやサーバーの作業で複数のツールを使う代わりに、単一のネイティブデスクトップ環境を提供する目的を説明しています。RustとGPUIを採用し、WebViewやElectronを使わない構成としています。

## 依存関係

- READMEはRustとGPUIを使用すると記載しています。個別の機能に必要な外部依存関係の全容は、提供された本文からは確認できません。

## 実行条件

- README記載の対応プラットフォームはmacOS arm64/x64、Windows x64/win32、Linux x64/arm64です。CLI手順にはnpmが登場します。個別機能の追加条件は不明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載のCLI・Agent Skill導入手順：
```bash
npm install -g @navop/cli@latest
navop skill install --target codex --scope user
```
これはREADMEに記載された手順であり、実行・再現性は確認していません。

## 変更履歴

- 2026-12-13: 初回登録
