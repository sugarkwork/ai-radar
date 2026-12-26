---
name: "Streamdown"
genre: "other"
url: "https://github.com/vercel/streamdown"
repo: "vercel/streamdown"
license: "unknown"
stars: 5828
language: "TypeScript"
created: "2025-08-15"
updated: "2026-12-24"
forks: 371
open_issues: 49
commits_30d: 60
commit_cadence: "daily"
commits_90d: 100
size_kb: 9214
archived: false
flags: ["unverified"]
risk_notes: "リポジトリのAPIメタデータではライセンスを確認できませんでした。利用条件は不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136417633658642618"]
fetched_at: "2026-12-26T00:01:31.284724+00:00"
---

# Streamdown

## 出来ること

- AIモデルの出力中にMarkdownを整形表示するReact向けライブラリです。未完了のMarkdownブロックを扱い、GitHub Flavored Markdownの表・タスクリスト・取り消し線、KaTeXによる数式、Mermaid図、Shikiによるコードのシンタックスハイライトに対応するとREADMEに記載されています。

## 目的・背景

- Markdownをトークン単位でストリーミング表示すると、ブロックが未完了の状態で描画する課題があるため、その用途向けに設計されたとREADMEに説明されています。

## 依存関係

- READMEの使用例ではReact、@ai-sdk/react、Streamdownのcode・mermaid・math・cjkプラグイン、KaTeXのCSSを読み込んでいます。これらは使用例に記載された構成であり、すべてが必須依存とは確認できません。Tailwind CSSを使う場合は、Streamdownの配布ファイルを検出対象にする@source設定が案内されています。

## 実行条件

- Reactアプリケーションでの利用例がREADMEにあります。Node.jsやReactの最低対応バージョン、対応OSは添付READMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i streamdown`でインストールします。
2. Tailwind CSSを使う場合、READMEの案内に従いCSSへ`@source "../node_modules/streamdown/dist/*.js";`を追加します。CSSファイルと`node_modules`の位置に合わせて相対パスを調整します。
3. Reactで`Streamdown`を読み込み、Markdown文字列を子要素として渡します。READMEの例では`isAnimating`にストリーミング状態を渡し、必要なプラグインを`plugins`に指定しています。

## 変更履歴

- 2026-12-26: 初回登録
