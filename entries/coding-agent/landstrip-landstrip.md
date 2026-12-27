---
name: "Landstrip"
genre: "coding-agent"
url: "https://github.com/landstrip/landstrip"
repo: "landstrip/landstrip"
license: "unknown"
stars: 107
language: "Rust"
created: "2026-06-01"
updated: "2026-12-26"
forks: 12
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22029
archived: false
flags: ["unverified"]
risk_notes: "READMEはLandstripをexperimentalと明記し、信頼できないコードには追加の隔離境界を推奨しています。シールドを指定しないrunはアクセス規則を強制しません。ライセンス欄の計測値はunknownです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/GitTrend0x/status/2132007735478632486"]
fetched_at: "2026-12-27T05:08:44.207997+00:00"
---

# Landstrip

## 出来ること

- コマンドのファイル・ネットワークアクセスをポリシーで設定し、Linuxのcontainer/machine、macOSのseatbelt、Windowsのappcontainer/restricted-userシールドで適用する。CLIのほかNode.js API、Varlink、PiおよびOpenCode向け拡張がREADMEに記載されています。

## 目的・背景

- コマンド実行をファイル・ネットワークポリシーで制限し、ジョブ管理やリソース設定も提供するツールです。READMEはexperimentalとし、信頼できないコードには追加の隔離境界を使うよう案内しています。

## 依存関係

- npm経由のCLI導入では `@landstrip/landstrip` を開発依存としてインストールします。READMEによるとnpmがx64またはarm64向けネイティブ実行ファイルを導入します。各シールドの前提条件はREADMEからは詳細不明です。

## 実行条件

- README記載の対応OSはLinux、macOS、Windowsです。ポリシーを実際に適用するにはシールドの選択が必要で、指定しないrunはアクセス規則を強制しません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmで導入後、`npx landstrip run -- node --version` で実行できます。アクセス規則を適用する例では、JSONポリシーを用意し、Linuxなら `-s container`、macOSなら `-s seatbelt` を指定して `npx landstrip check -s "$shield" -p policy.json`、続けて `npx landstrip run -s "$shield" -p policy.json -- <command>` を実行します。READMEにはWindows向けwalkthroughへのリンクもあります。

## 変更履歴

- 2026-12-27: 初回登録
