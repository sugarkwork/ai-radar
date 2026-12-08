---
name: "axe-core"
genre: "eval"
url: "https://github.com/dequelabs/axe-core"
repo: "dequelabs/axe-core"
license: "MPL-2.0"
stars: 7994
language: "HTML"
created: "2015-06-10"
updated: "2026-12-08"
forks: 1026
open_issues: 510
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 92
size_kb: 23860
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-08"
first_seen: "2026-12-08"
sources: ["https://x.com/RoundtableSpace/status/2121011405646381129"]
fetched_at: "2026-12-08T17:46:31.629454+00:00"
---

# axe-core

## 出来ること

- 公式READMEでは、axe-coreはWebサイトやHTMLベースのUIのアクセシビリティ検査エンジンと説明されている。テストでUIが表示・公開された時点にaxe.run()を呼び出し、violationsがあればエラーにする例が掲載されている。READMEによると、WCAG 2.0、2.1、2.2のルールとベストプラクティスを含み、検出に確信を持てない項目はincompleteとして返す。

## 目的・背景

- 通常の機能テストにアクセシビリティ検査を組み込み、開発の早い段階で確認する用途としてREADMEで紹介されている。READMEは、平均してWCAG問題の57%を自動検出できると説明している。また、incomplete項目には手動レビューが必要としている。この割合はREADME記載の説明であり、独立した実測値ではない。

## 依存関係

- README掲載の導入例はnpm install axe-core --save-dev、またはpnpm add --save-dev axe-core。テスト対象の各iframeにaxe.min.jsを読み込む例がある。

## 実行条件

- READMEはEdge 40以降、Chrome 42以降、Firefox 38以降、Safari 7以降をサポート対象として記載し、Internet Explorer 11は非推奨としている。JSDOMは限定サポートで、color-contrastルールは動作しないことが既知とされる。ChromeとFirefoxは各プルリクエストでテストされるが、他の記載ブラウザーは定期的なテストを試みるとの説明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install axe-core --save-dev`（または`pnpm add --save-dev axe-core`）で導入する。
2. テスト対象の各iframeに`node_modules/axe-core/axe.min.js`を読み込む。
3. 新しいUIが表示または公開された時点で`axe.run()`を呼び出し、`results.violations.length`が0より大きければエラーにする。

上記は公式READMEに掲載された手順で、実環境での動作は未確認。

## 変更履歴

- 2026-12-08: 初回登録
