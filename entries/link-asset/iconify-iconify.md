---
name: "Iconify"
genre: "link-asset"
url: "https://github.com/iconify/iconify"
repo: "iconify/iconify"
stars: 6466
forks: 213
open_issues: 22
size_kb: 22357
language: "TypeScript"
created: "2017-02-22"
updated: "2026-12-26"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 29
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/RealMarvelX/status/2132178640951493102"]
fetched_at: "2026-12-27T02:29:30.191774+00:00"
---

# Iconify

## 出来ること

- アイコン名を指定してアイコンを表示するコンポーネントを提供する。READMEによると、アイコンデータはIconify APIからオンデマンドで読み込まれる。HTMLや各種フロントエンドでの利用に加え、Figma、Sketch、Adobe XD向けプラグインも案内されている。

## 目的・背景

- 複数のアイコンライブラリを共通の仕組みで利用し、必要なアイコンデータを利用時に読み込むためのフレームワークとして説明されている。

## 依存関係

- READMEの説明では、通常のIconifyアイコンコンポーネントはアイコン表示にIconify APIを必要とし、APIなしでは動作しない。CSSアイコンコンポーネントは通常SVGとCSSで描画し、SafariではAPIをフォールバックとして利用する。

## 実行条件

- Webコンポーネントは複数のフレームワークで利用できるとREADMEに記載されている。Nuxt 3では`iconify-icon`をカスタム要素として設定する例が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象：Iconifyリポジトリ内のフレームワーク・コンポーネント等のコード。MIT License（SPDX-License-Identifier: MIT）。同梱・提供されるアイコンには適用されず、各アイコンセットのライセンスを個別に確認する必要がある。fetched_at: 2026-12-27（出典: https://github.com/iconify/iconify）
商用利用: 対象：Iconifyコード。MIT Licenseの対象範囲では商用利用を含む利用が可能（MITの条件に従い著作権表示と許諾表示を保持）。アイコン素材はセットごとに条件が異なるため、商用利用可否を一括では確認できない。コードやアイコンの再配布条件も各対象のライセンスに従う。fetched_at: 2026-12-27（出典: https://github.com/iconify/iconify）
クレジット表記: 対象：Iconifyコード。MIT Licenseの著作権表示および許諾表示の保持が条件。別途クレジット掲載の要否はREADMEに記載なし。アイコンはセットによって帰属表示が必要なものがあり、セット別確認が必要。fetched_at: 2026-12-27（出典: https://github.com/iconify/iconify）
対応ファイル形式: 対象：Iconifyコードリポジトリ。公式ファイル一覧で README.md、license.txt、package.json、pnpm-lock.yaml 等を確認。リポジトリのコード配布形式・対応バージョンを一律に定めた記載は確認できず、個別ファイル形式の網羅情報は不明。アイコンデータは別リポジトリでIconify JSON形式として提供され、SVGへの個別出力も案内されている。fetched_at: 2026-12-27（出典: https://github.com/iconify/iconify）

## 最短手順

- READMEでは、利用するフレームワークに対応したIconifyコンポーネントを選び、アイコン名を指定して表示する方法が案内されている。Nuxt 3でWebコンポーネントを使う場合は、`nuxt.config.ts`のVue compiler optionsで`iconify-icon`をカスタム要素として指定する。

## 変更履歴

- 2026-12-27: 初回登録
