---
name: "lochness"
genre: "coding-agent"
url: "https://github.com/ronyfadel/lochness"
repo: "ronyfadel/lochness"
stars: 54
forks: 0
open_issues: 0
size_kb: 61
language: "Python"
created: "2026-11-19"
updated: "2026-11-20"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 9
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2123740803851780413"]
fetched_at: "2026-12-25T21:42:31.032527+00:00"
---

# lochness

## 出来ること

- AppleのmacOS、アプリ、選択したXcode、およびインストール済みシミュレータランタイムに含まれるローカライズファイルをスキャンしてSQLiteデータベースを作成します。文字列の検索、Appleの用例に基づくカタログ用候補の出力、既存翻訳とAppleの文字列の照合ができます。READMEによると、初回スキャンでは対象ソースを選べ、`--langs`で保存するロケールを絞れます。

## 目的・背景

- READMEは、AppleのOS内で使われている訳語やUI表現を参照し、アプリの翻訳を既存のApple製品の表現に合わせる用途として説明しています。READMEにある例では、英語文字列を指定し、言語とプラットフォームを選んでAppleの訳語と使用箇所数を検索します。

## 依存関係

- CLIはPython 3.9以降で、標準ライブラリのみを使用するとREADMEに記載されています。iOS・watchOSの文字列を調べるにはXcodeでインストールしたシミュレータランタイムが必要です。Claude Codeプラグインとして使う場合は、README記載のマーケットプレイス追加とプラグインインストールを行います。

## 実行条件

- macOSが必要です。初回の`lochness scan`はローカルのApple製品・OS・選択したXcode・利用可能な最新シミュレータランタイムのローカライズファイルを読み、ユーザーのMac上にSQLiteデータベースを作ります。READMEはmacOS 26、iOS 27、watchOS 27の例として、約90言語の全体スキャンに4–5 GB、約10分、指定ロケールに絞った場合に約0.4 GB、約1分と記載しています。これらはREADMEの記載値です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Claude Codeプラグインの場合は、`/plugin marketplace add ronyfadel/lochness`、続けて`/plugin install lochness@lochness`を実行します。CLIのみの場合は`pipx install git+https://github.com/ronyfadel/lochness`または`uv tool install`を使う方法がREADMEに記載されています。インストール後、`lochness scan`でDBを作成し、例として`lochness lookup "Sign In" -l fr,de -p iOS`で検索できます。

## 変更履歴

- 2026-12-25: 初回登録
