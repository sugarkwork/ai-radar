---
name: "DOMPurify"
genre: "other"
url: "https://github.com/cure53/DOMPurify"
repo: "cure53/DOMPurify"
license: "Apache-2.0"
stars: 17598
language: "JavaScript"
created: "2014-02-17"
updated: "2026-12-20"
forks: 949
open_issues: 0
commits_30d: 29
commit_cadence: "daily"
commits_90d: 64
size_kb: 15614
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: GitHub APIのライセンス値はApache-2.0だが、READMEのライセンスバッジはMPL-2.0 OR Apache-2.0と記載。 GitHub APIのlicense値はApache-2.0ですが、READMEのバッジはMPL-2.0 OR Apache-2.0と記載しています。適用されるライセンス条件はLICENSE本文で確認してください。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/AKhomssi/status/2134728289944248788"]
fetched_at: "2026-12-20T20:38:30.127731+00:00"
---

# DOMPurify

## 出来ること

- 公式READMEはDOMPurifyをHTML、MathML、SVG向けのDOMベースのXSSサニタイザーと説明しています。HTML文字列などをsanitizeし、危険な内容を取り除いた結果を返すとしています。

## 目的・背景

- 公式READMEによると、DOMPurifyはHTMLをサニタイズしてXSS攻撃を防ぐことを目的としています。READMEはブラウザーが提供する技術を利用すると説明しています。

## 依存関係

- READMEの利用例では、ブラウザーで配布ファイルを読み込む方法と、`import DOMPurify from 'dompurify'` を使う方法を示しています。Node.jsでの利用にはjsdomを使うと記載されています。

## 実行条件

- READMEはJavaScriptとして動作し、Safari 10以降、Opera 15以降、Edge、Firefox、Chromeなどの現代的なブラウザーに対応すると説明しています。MSIEでは動作せず、MSIE対応の最新バージョンはv2.5.9と記載されています。Node.jsとjsdomのテスト対象としてv20、v22、v24、v26を挙げています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、配布ファイルを読み込んだ後に `const clean = DOMPurify.sanitize(dirty);` としてサニタイズします。HTMLだけに限定する場合は `DOMPurify.sanitize(dirty, { USE_PROFILES: { html: true } });` を使います。サニタイズ後にHTMLを変更すると効果を無効化する可能性があるとREADMEは注意しています。

## 変更履歴

- 2026-12-20: 初回登録
