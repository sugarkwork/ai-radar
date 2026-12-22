---
name: "SplitType"
genre: "other"
url: "https://github.com/lukePeavey/SplitType"
flags: ["unverified"]
risk_notes: "ライセンスは取得済み情報では不明。 GitHub APIでライセンスを確認できていません。"
repo: "lukePeavey/SplitType"
stars: 739
forks: 45
open_issues: 29
size_kb: 4513
language: "JavaScript"
created: "2014-11-07"
updated: "2023-12-03"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/e1genqq/status/2122081757101223992"]
fetched_at: "2026-12-21T13:44:14.524177+00:00"
---

# SplitType

## 出来ること

- 作者の説明では、HTMLテキストを行・単語・文字単位の要素に分割し、各単位を独立してアニメーションできます。ネストしたHTMLとUnicode絵文字を保持し、分割要素のクラス名も変更できます。

## 目的・背景

- GSAPのSplitTextに着想を得たJavaScriptライブラリです。特定のアニメーションライブラリに限定されず、分割した要素を取得して利用できます。

## 依存関係

- npm/yarnのsplit-typeパッケージ、またはunpkgのスクリプトで導入できます。READMEのリサイズ例ではlodashのdebounceを使用しています。必須の外部依存関係はREADMEでは確認できません。

## 実行条件

- READMEではChrome、Firefox、Edge、Safariを対応ブラウザーとし、Internet Explorerは非対応です。対象要素にfont-kerning: noneを指定します。flexコンテナー内では対象要素の幅を定義してください。行分割とネスト要素を併用すると予期しない改行が生じる場合があります。行分割または絶対配置では、幅の変更時に再分割が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `yarn add 'split-type'` で導入します。
2. 対象HTMLに `id="target"` を付け、CSSで `#target { font-kerning: none; }` を指定します。
3. `import SplitType from 'split-type'` を読み込み、`const text = new SplitType('#target', { types: 'words, chars' })` で分割します。
4. `text.words` と `text.chars` から要素配列を取得します。
5. 使用後は `text.revert()` で元のHTMLに戻します。

## 変更履歴

- 2026-12-22: 初回登録
