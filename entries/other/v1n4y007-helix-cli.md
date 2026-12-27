---
name: "HELIX CLI"
genre: "other"
url: "https://github.com/V1N4Y007/Helix-CLI"
repo: "V1N4Y007/Helix-CLI"
license: "MIT"
stars: 6
language: "Rust"
created: "2026-04-25"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 19
size_kb: 10782
archived: false
flags: ["unverified"]
risk_notes: "READMEのライセンス表示はMITバッジのみで、標準LICENSEファイルの有無や利用条件の詳細はこの資料から確認できない。READMEはLLMプロバイダー一覧の途中で終わっているため、対応プロバイダーの全容も不明。対象をスキャンするには明示的な書面許可が必要とREADMEが警告している。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/KOF97AI/status/2136855740732334148"]
fetched_at: "2026-12-27T04:49:18.509987+00:00"
---

# HELIX CLI

## 出来ること

- READMEによると、HELIX CLIはRust製のWeb脆弱性評価エージェントで、内蔵スキャナーWebSecScanによるクロール、フォーム・パラメーターの検出、ヘッダー・Cookieの監査、各種ペイロード検査を行う。外部セキュリティツールが利用可能な場合は7段階のスキャン工程で連携し、脆弱性レポートをHTML形式で生成すると説明されている。これらはREADMEの機能説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEでは、Web脆弱性評価、偵察、CVE照合、ペネトレーションテスト向けのRust製ツールと説明されている。利用は許可を得たセキュリティ評価、ペネトレーションテスト、CTF環境、防御研究に限定し、明示的な書面許可のない対象への検査は違法と警告している。

## 依存関係

- READMEは内蔵Rustスキャナーを外部依存なしで動作すると説明している。追加のスキャン工程は、ホスト上で利用可能と検出された外部CLIツールに応じて実行される。

## 実行条件

- READMEに記載された対応プラットフォームはWindows、Linux、Kali。外部ツールの検出にはWindowsでwhere、Linux/macOSでwhichを使うとの説明があるが、バッジの対応表記にはmacOSが含まれていないため、macOS全体の対応条件は確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEには、セキュリティ評価コマンドとして`/vulnscan <url>`（別名`/va`、`/pentest`）が記載されている。外部ツールのインストール手順は`HELIX-SEC.md`にあると案内されているが、その内容は今回の資料に含まれない。書面で許可された対象に限って利用すること。

## 変更履歴

- 2026-12-27: 初回登録
