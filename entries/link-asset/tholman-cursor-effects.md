---
name: "90s Cursor Effects"
genre: "link-asset"
url: "https://github.com/tholman/cursor-effects"
repo: "tholman/cursor-effects"
license: "unknown"
stars: 4117
language: "JavaScript"
created: "2016-01-15"
updated: "2026-12-23"
forks: 273
open_issues: 18
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 201
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/awe0_io/status/2135597067469025577"]
fetched_at: "2026-12-24T05:49:56.843499+00:00"
---

# 90s Cursor Effects

## 出来ること

- Webページ上で、Rainbow Cursor、Emoji Rain、Elastic Emoji、Ghost Following、Trailing Cursor、Text Flag Cursor、Following Dot、Bubbles Particles、Snowflake Particles、Fairy Dust、Clock Cursor、Character Cursorの効果を利用できます。READMEには、色・サイズ・軌跡の長さ、絵文字、テキスト、画像、パーティクル数などの設定例があります。

## 目的・背景

- READMEでは、以前のWebカーソル効果を現代向けに効率化して再現し、創造性やコードを学ぶきっかけにしたいと説明しています。

## 依存関係

- 利用時の依存関係についてREADMEに明記はありません。開発時はnpm installでRollupを導入すると説明されています。

## 実行条件

- Webページに配布スクリプトを読み込む方法、または新しいブラウザーでES moduleをimportする方法がREADMEに記載されています。npmパッケージとしても利用できます。システムのprefers-reduced-motion設定が有効な場合、カーソル効果は表示されないとREADMEにあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 不明（確認資料に明記なし）。
商用利用: 不明（確認資料に明記なし）。
クレジット表記: 不明（確認資料に明記なし）。
対応ファイル形式: 不明（確認資料に明記なし）。

## 最短手順

- README記載のscriptタグで https://unpkg.com/cursor-effects@latest/dist/browser.js を読み込み、ページのJavaScriptから `new cursoreffects.ghostCursor()` のように効果を生成します。特定の要素内に表示する場合は `{ element: targetElement }` を渡し、終了時はインスタンスの `destroy()` を呼びます。

## 変更履歴

- 2026-12-24: 初回登録
