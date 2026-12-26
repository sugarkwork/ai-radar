---
name: "Wrappli"
genre: "other"
url: "https://github.com/arikw/wrappli"
repo: "arikw/wrappli"
license: "GPL-3.0"
stars: 542
language: "Kotlin"
created: "2026-11-29"
updated: "2026-12-26"
forks: 42
open_issues: 13
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 4830
archived: false
flags: ["unverified"]
risk_notes: "アプリごとの保存領域やVPN経路などはREADMEに記載された作者側の説明で、独立した実機検証は未確認。VPN経路の分離にはアプリ単位で動作するVPNまたはファイアウォールが必要。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2132455424087707810"]
fetched_at: "2026-12-26T16:40:18.837974+00:00"
---

# Wrappli

## 出来ること

- Webサイトまたは端末内のHTMLファイルを、それぞれ独立したAndroidアプリとして作成し、端末上でビルド・インストールする。サイトごとに保存領域とログイン状態を分け、同じサイトのアプリを複製して複数アカウントで使える。アプリ単位のVPN・ファイアウォール設定に対応するほか、広告ブロック、ユーザースクリプト、実験的な拡張機能などを備えるとREADMEに記載されている。

## 目的・背景

- READMEでは、ホーム画面のショートカットではなく、Android上で別々のアプリとして扱われるWebViewアプリを作成し、サイトごとの保存領域やネットワーク経路を分離する用途を説明している。通知や一部PWA APIなど、WebViewアプリとして利用できない機能も明記されている。

## 依存関係

- READMEに記載された利用条件ではGoogle Play Servicesは不要。アプリごとに異なるVPN経路を使うには、アプリ単位で振り分けられるVPNまたはファイアウォールアプリが必要。

## 実行条件

- Android 10以降。スマートフォン、タブレット、Android TVに対応するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Wrappliでサイトのリンクを共有するか、アドレスまたはサイト名を入力する。読み取られたアプリ名・アイコン・色を確認して「Create app」をタップすると、端末上でビルドされインストールされる。端末内のHTMLファイルから作成することもできる。

## 変更履歴

- 2026-12-26: 初回登録
