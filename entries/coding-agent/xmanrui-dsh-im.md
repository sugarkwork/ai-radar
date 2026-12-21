---
name: "DSH-IM"
genre: "coding-agent"
url: "https://github.com/xmanrui/dsh-im"
repo: "xmanrui/dsh-im"
license: "MIT"
stars: 4158
language: "JavaScript"
created: "2026-08-14"
updated: "2026-12-14"
forks: 456
open_issues: 163
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 273022
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/Manorgw/status/2134802277697241412"]
fetched_at: "2026-12-21T01:34:30.701890+00:00"
---

# DSH-IM

## 出来ること

- READMEでは、DeepSeek HarnessにIMボットを接続し、1つのプラグイン設定画面で複数チャネルのボットを管理すると説明されている。組み込みチャネルとして、飛書、微信、钉钉、企業微信、企業微信アプリ、QQ、Slack、Telegram、Discord、WhatsApp、iMessageを列挙。各チャネルの接続方式やメッセージ機能は異なる。

## 目的・背景

- IMボットを通じてローカルのDeepSeek Harnessを利用できるようにするプラグインとして紹介されている。

## 依存関係

- README抜粋に依存パッケージの記載は確認できない。

## 実行条件

- READMEはHarness DesktopまたはWebでの導入手順を示している。Desktopは内蔵ターミナル、Webは現在のHarnessを起動したターミナルでコマンドを実行する。導入後はDesktopまたは`dsh web`を再起動し、Webではブラウザーを更新する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Desktopでは内蔵ターミナルで`dsh plugin --profile desktop add -w @xmanrui/dsh-im`を実行する。WebではHarnessを起動したターミナルで`dsh plugin --profile web add -w @xmanrui/dsh-im`を実行する。導入後、Desktopまたは`dsh web`を再起動し、Webはブラウザーを更新してから「設定 → IM机器人」を開く。

## 変更履歴

- 2026-12-21: 初回登録
