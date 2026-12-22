---
name: "Pow"
genre: "other"
url: "https://github.com/EmergeTools/Pow"
repo: "EmergeTools/Pow"
license: "MIT"
language: "Swift"
created: "2022-07-25"
updated: "2026-04-13"
forks: 203
open_issues: 20
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 26294
archived: false
stars: 4445
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135306207393132822"]
fetched_at: "2026-12-22T17:38:00.084633+00:00"
---

# Pow

## 出来ること

- SwiftUIの画面遷移エフェクトと、値の変更時に視覚・触覚効果を起こすChange Effectsを提供する。READMEには、スプレー、ハプティックフィードバック、ジャンプ、ピング、ライズ、シェイク、シャイン、スピンなどが記載されている。

## 目的・背景

- アプリにSwiftUIエフェクトを加えるためのライブラリ。READMEでは「Delightful SwiftUI effects for your app」と説明されている。

## 依存関係

- READMEに外部依存関係の一覧は記載されていない。

## 実行条件

- README記載の要件はiOS 15.0以降、macOS 12.0、Mac Catalyst 15.0以降。visionOSはbeta 6で、Xcode 15.1 beta 3が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Xcodeで「File」>「Add Package」を選び、https://github.com/EmergeTools/Pow を入力する。Swift Packageから追加する場合は依存関係に `.package(url: "https://github.com/EmergeTools/Pow", from: Version(1, 0, 0))` を加え、ターゲットのプロダクトに `.product(name: "Pow", package: "Pow")` を指定する。値の変更にエフェクトを付ける例として、ボタンに `.changeEffect(.spray { heart }, value: post.likes, isEnabled: post.isLiked)` を指定するコードがREADMEに掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
