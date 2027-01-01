---
name: "Antigravity 2.0 中文语言包 & 运行时汉化引擎"
genre: "coding-agent"
url: "https://github.com/qqxpee/antigravity2-cn"
repo: "qqxpee/antigravity2-cn"
license: "MIT"
stars: 3985
language: "JavaScript"
created: "2026-05-29"
updated: "2026-12-25"
forks: 188
open_issues: 0
commits_30d: 38
commit_cadence: "daily"
commits_90d: 100
size_kb: 5455
archived: true
flags: ["unverified"]
risk_notes: "リポジトリはアーカイブ済み。READMEはAntigravity v2.43.0以降向けと記載する一方、現行公式クライアントには簡体字・繁体字の標準対応があると説明している。README記載の機能・手順は独立実機検証していない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/bkdgiffug/status/2138744000396001697"]
fetched_at: "2027-01-01T19:43:02.339864+00:00"
---

# Antigravity 2.0 中文语言包 & 运行时汉化引擎

## 出来ること

- READMEによると、Antigravityクライアントに簡体字中国語・繁体字中国語・英語の切り替えUIを追加し、主画面、設定、メニュー、トレイ、Sidecarなどを翻訳する。Windows・macOS・Linux用の導入スクリプトを提供し、アンインストールして元の状態へ戻す手順も案内している。

## 目的・背景

- READMEは、Antigravity公式クライアントに簡体字中国語（zh-CN）と繁体字中国語（zh-TW）が標準搭載されたため、本リポジトリをアーカイブして日常更新を終了したと説明している。

## 依存関係

- READMEによると、注入・ASAR処理にNode.jsを使用する。Pythonやnpm installは不要と記載されている。

## 実行条件

- READMEの対象表記はAntigravity v2.43.0以降。Windowsはinstall_win.bat、macOSはinstall_mac.command、Linuxはinstall_linux.shを使用する。macOSや保護されたインストール先では権限設定が必要になる場合があるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得してAntigravityを完全終了し、OSに対応した導入スクリプトを実行する。対話メニューで簡体字または繁体字を選択し、導入後にクライアントを再起動する。復元は対応スクリプトのメニューでアンインストールを選ぶか、README記載の `node localization_engine.js --huifu` を実行する。

## 変更履歴

- 2027-01-01: 初回登録
