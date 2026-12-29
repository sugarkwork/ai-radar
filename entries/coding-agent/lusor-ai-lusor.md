---
name: "Lusor"
genre: "coding-agent"
url: "https://github.com/lusor-ai/lusor"
repo: "lusor-ai/lusor"
license: "MIT"
stars: 2619
language: "TypeScript"
created: "2026-10-01"
updated: "2026-12-28"
forks: 400
open_issues: 16
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15446
archived: false
flags: ["unverified"]
risk_notes: "READMEにあるAndroidWorldのスコアと実行時間・モデル費用は、2026年11月9日の本番Lusorビルドの結果であり、このリポジトリのオープンソースCLIやローカルランナーのベンチマークではない。Cloud Phonesは1台月40ドルで、Lusorアカウントとプランが必要。ローカルiPhone CLIにはMacとXcodeが必要。実機での独立検証は未実施。"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/GitTrend0x/status/2137707696862167046"]
fetched_at: "2026-12-29T01:20:06.976507+00:00"
---

# Lusor

## 出来ること

- READMEによると、Lusorは実機のiOS・Androidアプリを、対応するAIエージェント、`@lusor/sdk`、`npx lusor-ai`から操作する。既知の操作フローは`phone.*`スクリプトで実行し、画面が変化した場合はAIエージェントに処理を引き継げるとしている。AndroidではChromeにPlaywrightをCDP経由で接続する方法も記載されている。これらはREADMEの説明であり、独立した実機検証結果ではない。

## 目的・背景

- READMEは、開発者が自分でビルドしたアプリを試すシミュレーターと、App Store由来の実アプリやサインイン済みの利用者状態を扱うLusorの対象を区別している。実機またはクラウド上の端末で、実際のアプリを操作する用途として説明されている。

## 依存関係

- READMEに記載された接続条件は端末・方式によって異なる。Androidのローカル接続はWi-Fi（`adb connect`またはWireless Debugging）、USB `adb`、Android Emulatorに対応。ローカルiPhoneは、`--wda-url`で接続するWebDriverAgentランナー、USB `iproxy`、またはiOS Simulatorを利用する。ローカルiPhone CLIの実行にはMacとXcodeが必要。

## 実行条件

- READMEのローカルCLI手順は、`npx lusor-ai devices`で接続端末を確認し、`npx lusor-ai scrape app://settings --formats markdown`で画面を取得する例を示す。AIモデルキーなしで画面を読む例として記載されている。ローカルAndroid CLIはLusorアカウント不要。Lusor MCPやCloud Phonesの利用にはLusorアカウントが必要で、Cloud Phonesは1台月40ドルとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 接続済み端末を`npx lusor-ai devices`で列挙し、`npx lusor-ai scrape app://settings --formats markdown`を実行して設定画面をMarkdown形式で取得する。READMEには続けて`npx lusor-ai interact`を使い、画面状態を読み取って参照IDをタップする例もある。記載されたコマンド例の実行結果は独立検証していない。

## 変更履歴

- 2026-12-29: 初回登録
