---
name: "fonteditor-core"
genre: "other"
url: "https://github.com/kekee000/fonteditor-core"
repo: "kekee000/fonteditor-core"
license: "MIT"
stars: 386
language: "JavaScript"
created: "2015-07-19"
updated: "2026-10-05"
forks: 75
open_issues: 21
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2288
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/e1genqq/status/2126431478204567638"]
fetched_at: "2026-11-29T02:38:49.016023+00:00"
---

# fonteditor-core

## 出来ること

- READMEによると、TTF、WOFF、WOFF2、EOT、SVGの読み書きと、OTFの読み込み・TTFへの変換に対応する。グリフの調整、SVGからのグリフ生成、フォントの最適化・統合・検索などの機能も記載されている。

## 目的・背景

- フォント形式の読み書きや変換、グリフ操作をJavaScriptから行うためのコアライブラリ。READMEには現代的なバンドラー向けのESM互換性とTypeScript型定義も記載されている。

## 依存関係

- READMEの使用例では、WOFF圧縮・展開用の関数をオプションで渡せる。WOFF2の読み書きには、事前に`woff2.init()`を呼び出す必要がある。その他の依存関係は添付READMEから確認できない。

## 実行条件

- README記載の条件はNode.js 12.0以上、またはChrome・Safariブラウザー。WOFF2を使う場合は初期化が必要で、ブラウザーではWASMファイルのパスを指定する例が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`createFont(buffer, { type: 'ttf' })`でフォントを読み込み、`font.write({ type: 'woff' })`でWOFF形式のバッファーを作成する。WOFF2を扱う場合は先に`woff2.init()`を実行する。

## 変更履歴

- 2026-12-04: 初回登録
