---
name: "flowdown"
genre: "coding-agent"
url: "https://github.com/localixai/flowdown"
repo: "localixai/flowdown"
license: "MIT"
stars: 57
language: "TypeScript"
created: "2026-11-10"
updated: "2026-12-26"
forks: 6
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 100
size_kb: 95303
archived: false
flags: ["unverified"]
risk_notes: "READMEの速度・サイズの数値は作者側の記載で、独立した検証結果ではありません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/ai_hakase_/status/2136666565659537481"]
fetched_at: "2026-12-26T09:02:19.450326+00:00"
---

# flowdown

## 出来ること

- AIの応答をストリーミング表示するMarkdownレンダラー。GitHub Markdownに加えて、手順、タブ、図表、コールアウト、ソース、図、数式、操作可能なコントロールを扱う。React、ターミナル、静的HTML、DOM、Web Components、Rust向けの利用先がREADMEに記載されている。

## 目的・背景

- ストリーミング中の未完成なMarkdownを描画し、更新のたびに応答全体を再解析せず、書き込み中のブロックだけを解析する設計とREADMEに説明されている。

## 依存関係

- READMEは依存関係なしと記載。React向け利用にはReact 18または19が必要。

## 実行条件

- npmパッケージは `npm install @localix-ai/flowdown` で導入する例がある。React利用例では `@localix-ai/flowdown` と `@localix-ai/flowdown/styles.css` を読み込む。React以外の利用先もREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`npm install @localix-ai/flowdown` を実行し、Reactコードで `Markdown` を読み込む。`<Markdown streaming={!done}>{text}</Markdown>` の形で応答テキストとストリーミング状態を渡す。手順・タブなどの形式をモデルに出力させる場合は、システムプロンプトに `answerFormatPrompt()` を追加する方法も記載されている。

## 変更履歴

- 2026-12-26: 初回登録
