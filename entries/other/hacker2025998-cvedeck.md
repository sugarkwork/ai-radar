---
name: "CVEDeck"
genre: "other"
url: "https://github.com/HACKER2025998/cvedeck"
repo: "HACKER2025998/cvedeck"
license: "MIT"
stars: 449
language: "Rust"
created: "2026-12-05"
updated: "2026-12-05"
forks: 106
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 2858
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: README冒頭のプラットフォーム表示はLinuxのみだが、Install節ではWindows 10/11向け手順・インストーラーも記載されており、対応OSの説明が不一致。 READMEではWindows 10/11にも対応すると記載されていますが、ヘッダーのプラットフォーム表示はLinuxのみです。対象OSの実際の対応状況はREADME内で一貫して確認できません。初回起動時のデータ取得量・所要時間はREADME記載値で、独立確認されていません。"
type: "repo"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Dinosn/status/2132373948775932058"]
fetched_at: "2026-12-15T22:37:22.683371+00:00"
---

# CVEDeck

## 出来ること

- READMEによると、NVD、OSV/GitHub Advisory Database、CISA KEV、EPSS、Exploit-DB、Metasploit、nuclei、GitHub上のPoCなどの情報をローカルSQLiteデータベースに取り込み、脆弱性、影響する製品・バージョン、悪用情報、修正情報、関連ツールや練習ラボを関連づけて閲覧できます。Claudeアシスタントはローカルライブラリを検索して回答すると説明されています。これらはREADMEの説明で、独立した動作確認ではありません。

## 目的・背景

- READMEはCTF、教育、許可されたテスト向けとしています。

## 依存関係

- READMEでは、ソースからの導入時に不足パッケージやRustをインストールすると説明しています。WindowsではRustとVisual Studio C++ Build Toolsをwingetで導入する場合があります。Claudeアシスタントの利用にはAnthropic APIキーが必要です。

## 実行条件

- README記載の導入対象はArch系、Ubuntu/Debian/Kali/Mint/Pop!_OS、Fedora、Windows 10/11です。ヘッダーのプラットフォーム表示はLinuxのみで、Windows対応についてREADME内に不一致があります。初回起動時にデータをダウンロードし、READMEは約1 GB、20〜40分と記載しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: `git clone https://github.com/HACKER2025998/cvedeck && cd cvedeck` の後、Linuxでは `./install.sh`、Windowsでは `powershell -ExecutionPolicy Bypass -File install.ps1` を実行します。`./install.sh --yes` は質問なしで進める指定、`./install.sh --uninstall` はアンインストール用です。導入・実行は独立確認されていません。

## 変更履歴

- 2026-12-15: 初回登録
