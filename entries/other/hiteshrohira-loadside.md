---
name: "Loadside"
genre: "other"
url: "https://github.com/HiteshRohira/loadside"
repo: "HiteshRohira/loadside"
license: "MIT"
stars: 130
language: "Rust"
created: "2026-11-24"
updated: "2026-12-29"
forks: 2
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 23
size_kb: 16489
archived: false
flags: ["unverified"]
risk_notes: "READMEにある機能・効果は作者の説明に基づくもので、独立した実機検証は未確認。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/RoundtableSpace/status/2138043636831203439"]
fetched_at: "2026-12-30T05:23:12.017027+00:00"
---

# Loadside

## 出来ること

- macOS向けのiOSアプリ署名・サイドロード用アプリ。Apple IDで署名し、USBまたはWi-FiでiOS端末にインストールできる。無料アカウントのプロファイル期限前にバックグラウンドで再署名する機能や、GitHub ReleasesからのIPA導入機能もREADMEに記載されている。

## 目的・背景

- 無料アカウントでは署名済みアプリのプロファイルが7日で期限切れになるとして、期限前の自動再署名を提供する。READMEは無料アカウントの週10 App ID制限と端末ごとの3アプリ枠についても説明している。

## 依存関係

- READMEでは、ソースからのビルドにRustとXcodeまたはCommand Line Tools 26以降が必要とされている。

## 実行条件

- macOS 14以降。READMEの配布手順はApple silicon向け。Intel Macではソースからのローカルビルド手順が案内されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Apple silicon向けZIPをダウンロードして展開し、Loadside.appを/Applicationsへ移動する。初回起動時は未公証アプリのため、README記載のxattrコマンドでquarantine属性を削除して起動する。初回セットアップでApple IDにサインインし、端末をUSB接続して信頼設定を行う。Wi-Fi利用には初回のUSB接続によるWi-Fi同期設定が必要。

## 変更履歴

- 2026-12-30: 初回登録
