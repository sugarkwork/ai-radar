---
name: "GlassForSlabs（直板也要玻璃）"
genre: "other"
url: "https://github.com/VincentGan260/GlassForSlabs"
flags: ["unverified"]
risk_notes: "他アプリの設定ファイルを変更・ロックする場合があり、更新後の設定に影響する可能性がある。作者は事前バックアップを推奨。通常の署名では動作しない場合があり、表示結果はOS・機種・アプリ版・アカウントに依存する。TikTokは読み取り専用。"
repo: "VincentGan260/GlassForSlabs"
stars: 273
forks: 15
open_issues: 8
size_kb: 11398
language: "Objective-C"
created: "2026-12-16"
updated: "2026-12-18"
archived: false
license: "GPL-3.0"
commits_30d: 16
commits_90d: 16
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134427593827045864"]
fetched_at: "2026-12-21T14:57:38.543686+00:00"
---

# GlassForSlabs（直板也要玻璃）

## 出来ること

- 微信、QQ、小紅書、Xなどの既存UIスタイルを個別または一括で切り替える。対象アプリによって変更範囲が異なり、一部は下部ナビゲーションのみ。TikTokは状態確認のみ。

## 目的・背景

- 作者によると、対象アプリのローカル設定を変更し、アプリ自身が持つUIスタイルを有効化する。設定状態と実際の表示は一致しない場合がある。ライセンスはGPL-3.0-or-later。

## 依存関係

- ソースビルドにはmacOSとiOS 26 SDKを含むXcodeが必要。READMEでは署名にSideStore等を案内している。

## 実行条件

- iPhoneおよびiOS 26.0以上が必要。対象アプリを事前に起動し、操作前に完全終了する。iCloud DriveとVoiceShortcutsサービス等の状態を確認する。QQ 9.3.95はiOS 27以上を要求し、iPhone SE非対応とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 対象アプリで利用アカウントを確認して完全終了する。GlassForSlabsで対象を選び「检查当前状态」を押し、「液态玻璃」を有効化する。完了後に対象アプリを再起動する。復元時は対象アプリを終了してスイッチを無効化する。バックアップがない場合、完全復元は保証されない。

## 変更履歴

- 2026-12-22: 初回登録
