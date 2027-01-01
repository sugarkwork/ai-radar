---
name: "Mobile Runner"
genre: "mcp-server"
url: "https://github.com/nassim-arifette/mobile-runner"
repo: "nassim-arifette/mobile-runner"
license: "Apache-2.0"
stars: 1613
language: "Rust"
created: "2026-12-18"
updated: "2026-12-30"
forks: 251
open_issues: 3
commits_30d: 92
commit_cadence: "daily"
commits_90d: 92
size_kb: 37765
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明では、Windows/Linux上のiPhone対応は実験的。投稿にある44台iPhone、31台iPhone＋5台Android、12台Androidという構成は、提示されたREADME本文では確認できない。READMEの利用条件では、Windows/LinuxでiPhoneを使う場合にAppleソフトウェアは同梱されず、関連規約の確認が案内されている。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/lwssfxhj/status/2138655166907994622"]
fetched_at: "2027-01-01T18:24:56.899945+00:00"
---

# Mobile Runner

## 出来ること

- AndroidとiPhoneのシミュレーターを同じコンピューター上で並行して実行し、ブラウザー上のStudio、CLI、AIエージェントから操作できる。READMEは、MCP経由の52ツール、デバイスグループの起動、アプリのビルドを複数端末へ一括アップロードする機能、端末間のテスト比較を案内している。

## 目的・背景

- 同一ホストで複数のAndroid・iPhone環境を動かし、端末をまたいだアプリ操作やテストを行うためのツールとして説明されている。投稿に記載された大規模台数構成は、提示されたREADME本文からは確認できない。

## 依存関係

- Androidの初回セットアップにはJDK 17以降とハードウェアアクセラレーションが必要。macOSでiPhoneシミュレーターを使う場合はXcode、iOS Simulatorランタイム、Node.js、Appiumが必要とREADMEにある。Windows/LinuxのiPhone対応は実験的で、Appleソフトウェアは同梱されない。

## 実行条件

- README記載のv0.2.0配布物はWindows x64、Linux x64、macOS Apple silicon、macOS Intel向け。Linuxはglibc 2.28以降が必要。AndroidはWindowsでWHPX、LinuxでKVM、macOSでApple HVFを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- AndroidではJDK 17以降を導入し、ハードウェアアクセラレーションを有効にして、`mobile-runner setup android` を一度実行する。その後 `mobile-runner studio` を起動し、ブラウザーのStudioで端末のStartを選ぶ。READMEには例として `mobile-runner run examples/android-settings.json` も記載されている。

## 変更履歴

- 2027-01-01: 初回登録
