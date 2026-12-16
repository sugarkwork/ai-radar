---
name: "Typed.js"
genre: "link-asset"
url: "https://github.com/mattboldt/typed.js"
repo: "mattboldt/typed.js"
license: "unknown"
stars: 16284
language: "JavaScript"
created: "2013-05-25"
updated: "2026-01-25"
forks: 1733
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 5939
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-16"
first_seen: "2026-12-16"
sources: ["https://x.com/N01ennn/status/2121695892738629808"]
fetched_at: "2026-12-16T05:47:01.288770+00:00"
---

# Typed.js

## 出来ること

- 公式READMEによると、任意の文字列を設定速度で入力表示し、入力済み文字列を消去して次の文を表示するJavaScriptライブラリ。文字列の一時停止、共通部分を残すsmartBackspace、ループ、カーソル表示などを設定できる。READMEにはESM、React、CDNでの導入例がある。

## 目的・背景

- 静的なHTMLに文字列を置き、stringsElementで読み込む方法もREADMEに掲載されている。READMEは、JavaScript無効時や検索エンジンにも文字列を見せられる方法として説明している。

## 依存関係

- READMEはビルドツール利用時のNPMまたはYarnによるインストールを案内し、React利用例ではReactとTyped.jsをimportしている。その他の依存関係は添付READMEから確認できない。

## 実行条件

- READMEにはビルドツール向けのESM例、React例、ブラウザでCDNのUMDファイルを読み込む例がある。必要なNode.js、ブラウザのバージョン等の条件は添付READMEから確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのCDN例: HTMLに`<span id="element"></span>`を置き、`https://unpkg.com/typed.js@3.0.0/dist/typed.umd.js`を読み込む。その後、`new Typed('#element', { strings: ['<i>First</i> sentence.', '&amp; a second sentence.'], typeSpeed: 50 });`で初期化する。

## 変更履歴

- 2026-12-16: 初回登録
