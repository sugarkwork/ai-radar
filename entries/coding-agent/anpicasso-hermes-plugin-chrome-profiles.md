---
name: "hermes-plugin-chrome-profiles"
genre: "coding-agent"
url: "https://github.com/anpicasso/hermes-plugin-chrome-profiles"
repo: "anpicasso/hermes-plugin-chrome-profiles"
license: "unknown"
stars: 23
language: "Python"
created: "2026-03-17"
updated: "2026-12-15"
forks: 10
open_issues: 2
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 12
size_kb: 782
archived: false
flags: ["unverified"]
risk_notes: "READMEが説明する機能・制約は作者の記述に基づき、独立した動作確認は未実施。ライセンスはGitHub APIでunknown。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2132324743885848884"]
fetched_at: "2026-12-26T21:57:48.817286+00:00"
---

# hermes-plugin-chrome-profiles

## 出来ること

- Hermesのブラウザツールを、名前付きのChromium系ブラウザへCDP経由で切り替えるプラグイン。READMEによると、切り替え先ブラウザのCookieやログインセッションを利用し、browser_exec、組み込みブラウザ操作ツール、browser_vault_fillなどに適用される。プロファイルの一覧表示、切り替え、接続先 override の解除をツールまたはスラッシュコマンドで行う。

## 目的・背景

- 仕事用・個人用・スクレイピング用などの専用ブラウザプロファイルや、別マシン上のリモートブラウザをHermesから利用するためのプラグイン。READMEは、普段使いのブラウザの既定データディレクトリを直接指定せず、Hermesの browser.use_real_profile 設定を使うよう案内している。

## 依存関係

- Hermes >=0.23.1,<2.0.0 と、Chrome、Chromium、Brave、Brave Origin、Edgeのいずれかが必要。FirefoxとCamofoxはCDP非対応のため対象外。

## 実行条件

- Hermesのprofileにあるconfig.yamlへplugins.entries.chrome-profiles.settings.profilesを設定し、プロファイルごとにremote-debugging portを指定する。hostを設定するとリモート接続となり、プラグインはブラウザを起動しない。起動オプション変更はプラグインが次にブラウザを起動するときに反映される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `hermes plugins install anpicasso/hermes-plugin-chrome-profiles` を実行する。2. Hermesのprofileのconfig.yamlへREADME記載のprofiles設定を追加する。3. `browser_profile(name="work")` または `/browser-profile work` で切り替える。設定例と他の利用例はREADMEを参照。

## 変更履歴

- 2026-12-26: 初回登録
