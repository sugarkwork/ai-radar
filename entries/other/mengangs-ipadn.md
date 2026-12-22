---
name: "iPadn"
genre: "other"
url: "https://github.com/mengangs/ipadn"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はGitHubからIPAを取得する手順を一般的に説明しているが、READMEでは公開配布はv2.3.5までで、以降はスポンサー経由と明記されている。 公開コードと公開配布は v2.3.5 で固定されている。READMEによれば v2.3.6以降の未署名IPAと同版ソースはスポンサー経由の配布。元投稿のX月額260元という価格や特定旧版の取得可否はREADMEでは確認できない。作者は非公式配布元でのApple ID・認証コード入力に警告している。"
repo: "mengangs/ipadn"
stars: 3969
forks: 307
open_issues: 0
size_kb: 39764
language: "Swift"
created: "2026-10-12"
updated: "2026-12-21"
archived: false
license: "GPL-2.0"
commits_30d: 29
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Chenfacai0/status/2134805548910702734"]
fetched_at: "2026-12-21T13:46:02.286096+00:00"
---

# iPadn

## 出来ること

- 作者によると、iPhone・iPadから所有するiPhone、iPad、Apple TV、Mac向けアプリを検索・取得できる。履歴バージョン、配信終了アプリ、177の商店地区の管理、複数地区の価格比較に対応する。TestFlight関連機能は実験的で、資格やApple側の方針に依存する。

## 目的・背景

- 複数のApple IDや商店地区をアプリ内で管理し、購入履歴や旧バージョンへのアクセスをまとめるためのツール。公開READMEはGPL-2.0-or-laterを明記している。

## 依存関係

- Apple IDと二要素認証が必要。READMEでは標準版・精簡版の未署名IPAとAltStore源に言及している。ビルド時の依存関係一覧は提示されたREADMEから確認できない。

## 実行条件

- iOS / iPadOS 16以降。公開版はv2.3.5まで。TestFlightの動作はテスト資格、ネットワーク規則、Apple側のサービスに左右される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 公式リポジトリの公開リリースを確認する。2. 対応版を導入し、Apple IDと二要素認証でログインする。3. 「設定 › 外観とアイコン › 商店地区」で地区を選択・並べ替えする。4. アプリを検索し、詳細画面で履歴バージョンを選択する。IPAの具体的な署名操作は提示READMEに記載がない。

## 変更履歴

- 2026-12-22: 初回登録
