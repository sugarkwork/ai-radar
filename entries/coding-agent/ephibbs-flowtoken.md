---
name: "FlowToken"
genre: "coding-agent"
url: "https://github.com/Ephibbs/flowtoken"
repo: "Ephibbs/flowtoken"
license: "MIT"
stars: 570
language: "TypeScript"
created: "2024-07-11"
updated: "2026-12-26"
forks: 30
open_issues: 10
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 329
archived: false
flags: ["unverified"]
risk_notes: "投稿は「8つのオープンソースライブラリ」と紹介しているが、添付READMEから確認できるのはFlowTokenの機能とMITライセンスのみ。投稿内での位置づけや他の7件との関係は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/awe0_io/status/2138540059800547777"]
fetched_at: "2026-12-31T20:51:01.041712+00:00"
---

# FlowToken

## 出来ること

- ReactでLLMのストリーミングテキストをMarkdown表示し、新しい単語または文字をフェード、ぼかし、スライドなどでアニメーションする。未完成のMarkdownは表示せず、長い回答も高速に保つとREADMEは説明している。コードハイライト、数式プラグイン、カスタムコンポーネントにも対応する。

## 目的・背景

- LLMから届くテキストをストリーミング中に表示しながら、追加部分へアニメーションを適用するためのReactコンポーネント。

## 依存関係

- React 18以降が必要。数式表示にはremark-math、rehype-katex、katexを追加でインストールする。

## 実行条件

- npmでflowtokenをインストールして利用する。Node.jsからrequireする場合はNode 20.19、22.12以降が必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install flowtoken` の後、`AnimatedMarkdown` と `flowtoken/styles.css` を読み込み、`<AnimatedMarkdown content={text} animation="fadeIn" />` のように使用する。contentには新着分だけでなく、その時点までの全文を渡す。メッセージのkeyはストリーミング中に維持する。

## 変更履歴

- 2026-12-31: 初回登録
