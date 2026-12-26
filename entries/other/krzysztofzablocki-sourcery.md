---
name: "Sourcery"
genre: "other"
url: "https://github.com/krzysztofzablocki/Sourcery"
repo: "krzysztofzablocki/Sourcery"
license: "MIT"
stars: 8032
language: "Swift"
created: "2016-12-11"
updated: "2026-12-07"
forks: 631
open_issues: 95
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 14
size_kb: 58925
archived: false
flags: ["unverified"]
risk_notes: "READMEには利用者数や開発時間の節約など作者側の主張があるが、独立した検証は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/hsianghui/status/2132437458516353516"]
fetched_at: "2026-12-26T17:31:29.557854+00:00"
---

# Sourcery

## 出来ること

- Swiftソースを解析し、テンプレートを使って定型コードを生成する。READMEではEquality/Hashing、enum cases、lenses、mocks/stubs、Codable関連などを用途として挙げている。

## 目的・背景

- 定型コードの手書きを減らし、独自テンプレートでコード生成を自動化するためのツール。READMEの「数万行を節約」「人為的ミスをなくす」といった効果表現は作者側の説明で、独立した実測結果ではない。

## 依存関係

- READMEはAppleのSwiftSyntaxを基盤とすると説明している。個別の依存パッケージ一覧はこの資料から確認できない。

## 実行条件

- READMEにはmacOSおよびUbuntu x86_64向けCIバッジがある。Linux対応については別ページを案内している。バイナリ、Homebrew、CocoaPods、Mint、ソースビルドなどの導入方法を掲載。Swift Package Managerでビルドする場合、JSテンプレートはまだサポートされないと記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のCLI例: `./bin/sourcery --sources <sources path> --templates <templates path> --output <output path>`。Swift Packageプラグインでは、依存関係を追加して対象ディレクトリのルートに `.sourcery.yml` を置き、`swift package --allow-writing-to-package-directory sourcery-command` を実行する。

## 変更履歴

- 2026-12-26: 初回登録
