---
name: "WeChat Intelligence Hub"
genre: "rag"
url: "https://github.com/Rion-Wu-tech/wechat-intelligence-hub"
flags: ["unverified"]
risk_notes: "初回の鍵取得ルートは候補扱いで、READMEでは新規環境での実地試験が未完了とされています。WindowsはCI実行記録の記載があり、保守者の実機確認はmacOSについて明記されています。全環境・全微信版での動作は確認されていません。"
repo: "Rion-Wu-tech/wechat-intelligence-hub"
stars: 2956
forks: 2775
open_issues: 12
size_kb: 2537
language: "Python"
created: "2026-09-04"
updated: "2026-12-05"
archived: false
license: "AGPL-3.0"
commits_30d: 12
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:59:26.841260+00:00"
---

# WeChat Intelligence Hub

## 出来ること

- ローカルの微信履歴を検索・分析し、連絡先の履歴、グループチャットの話題、返信待ち、約束、商機、再連絡の手がかりなどを含むレポートを生成するリポジトリです。READMEではMarkdownとインタラクティブHTMLの出力が説明されています。Readerは読み取り専用で、メッセージを代理送信しないと記載されています。

## 目的・背景

- 微信のローカルチャットを、検索・確認・行動に使える個人向け情報として扱うことを目的としています。READMEによると、クラウド上のウェブチャットのみで本機ファイルや端末にアクセスできない環境からは、ローカル微信データを直接読み取れません。

## 依存関係

- README記載の手動インストールでは、macOS/Linux向けにインストールスクリプト、Windows向けにPowerShellとPython 3.10以降のx64環境が案内されています。HTML出力にはPandocが必要で、HTMLサニタイズ用のnh3は独立した仮想環境に導入すると説明されています。

## 実行条件

- READMEでは、macOS/LinuxおよびWindowsでの利用手順が示されています。完全な履歴の利用には、本人が許可したローカルデータベースとアクセス材料が必要です。初回鍵取得の候補手順は標準設定では無効で、README上で実機の初回接続試験が完了していないものがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手動導入例では、リポジトリを取得してディレクトリへ移動した後、macOS/Linuxでは `./scripts/install.sh --with-sqlcipher --with-html`、Windowsでは ` .\scripts\install.ps1 -WithSqlcipher -WithHtml` を実行します。導入後にReaderの自己診断またはアクセス状態確認を行う手順も記載されています。HTML出力が不要な場合の依存条件は、READMEの各手順を参照してください。

## 変更履歴

- 2027-01-01: 初回登録
