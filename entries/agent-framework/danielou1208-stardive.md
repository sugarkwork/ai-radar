---
name: "Stardive"
genre: "agent-framework"
url: "https://github.com/DanielOu1208/stardive"
repo: "DanielOu1208/stardive"
stars: 602
forks: 105
open_issues: 1
size_kb: 14725
language: "Swift"
created: "2026-12-16"
updated: "2026-12-18"
archived: false
license: "Apache-2.0"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/linfeng733/status/2134955834539114908"]
fetched_at: "2026-12-21T13:02:21.353052+00:00"
---

# Stardive

## 出来ること

- READMEによると、音声指示でiPhoneのアプリをタップ、入力、スワイプする。操作モデルと音声入力モデルを個別に選択できる。送信・投稿・支払い・削除を検知した場合、既定で3秒のキャンセル猶予を設ける。

## 目的・背景

- iPhone上のアプリを音声で操作する実験的なエージェント。操作モデルが画面を基にアクションを出力し、端末側のrunnerが操作を実行する。

## 依存関係

- ソース構築にはXcode 27、XcodeGen、iproxy、Python 3、OpenRouter APIキーが必要。Sonioxキーは任意。READMEはプロバイダー料金が発生すると説明している。

## 実行条件

- iOS 27以降のiPhone、Mac、Xcode 27、Apple IDが必要。Developer Modeを有効化し、USB接続でMacを信頼する。WindowsとLinuxでのセットアップはREADMEでは未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 最新リリースからStardive.ipaとiCTRLUITests-Runner.ipaを取得し、チェックサムを確認して自分のAppleアカウントで両方に署名する。
2. READMEからINSTALL.mdを参照して端末に準備する。
3. Settings → API KeysでOpenRouterキーを保存する。必要に応じてSonioxも設定する。
4. モデルを選び、Talkを押してマイク権限とrunnerとのペアリングを承認する。再起動後はrunnerの再起動が必要。

## 変更履歴

- 2026-12-22: 初回登録
