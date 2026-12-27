---
name: "SignDrop"
genre: "other"
url: "https://github.com/MSNightmare/SignDrop"
repo: "MSNightmare/SignDrop"
license: "MIT"
stars: 578
language: "C"
created: "2026-11-10"
updated: "2026-11-10"
forks: 170
open_issues: 4
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 550
archived: false
flags: ["malicious", "unverified"]
risk_notes: "READMEはPoCがSYSTEMシェルを起動すると述べ、さらに任意のアンチマルウェア製品の保護を無効化できると主張している。悪用可能性を伴う権限昇格・防御回避の内容。 SYSTEM権限への昇格やセキュリティ製品の保護回避に使えるとREADMEは主張しているが、独立した検証は未確認。影響範囲や修正状況もこの資料だけでは確定できない。README中の「Windows導入環境の約80%」という推定には根拠が示されていないため採用しない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/shenxiankk/status/2131460256047731006"]
fetched_at: "2026-12-27T15:32:40.012625+00:00"
---

# SignDrop

## 出来ること

- Windows CLFSの認証ファイル「.cnpf」の作成時に生じる権限処理の問題を示すPoC。READMEは、条件が揃うとSYSTEM権限の取得やアンチマルウェア製品の保護回避につながると主張している。これらの効果は独立検証していない。

## 目的・背景

- READMEによると、CLFS認証緩和策の導入後も、認証ファイルが元ファイルのDACLを引き継ぐことと、特権プロセスが関連ファイルを開く際の処理が問題になるという。作者はこの問題を「SignDrop」と呼んでいる。

## 依存関係

- READMEでは依存関係の一覧を確認できない。

## 実行条件

- READMEはWindows 11 26H2および実験段階のWindows Server 2025構成での検証を作者の報告として記載している。必要なビルド、設定、依存関係の詳細はこの資料だけでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PoCの実行や脆弱性確認の操作手順は掲載しない。READMEはレジストリのCLFS Authentication Mode値を影響判定の手がかりとして挙げているが、記載された判定の正確性は独立検証していない。

## 変更履歴

- 2026-12-27: 初回登録
