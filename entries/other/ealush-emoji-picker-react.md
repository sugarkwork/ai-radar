---
name: "Emoji Picker React"
genre: "other"
url: "https://github.com/ealush/emoji-picker-react"
repo: "ealush/emoji-picker-react"
license: "MIT"
stars: 1482
language: "TypeScript"
created: "2017-05-19"
updated: "2026-12-27"
forks: 213
open_issues: 19
commits_30d: 88
commit_cadence: "daily"
commits_90d: 100
size_kb: 177969
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/awe0_io/status/2137504941988253702"]
fetched_at: "2026-12-28T17:14:16.852667+00:00"
---

# Emoji Picker React

## 出来ること

- React向けの絵文字ピッカーを提供する。完成済みコンポーネントと、検索・カテゴリ移動・一覧などを組み合わせるheadless形式がある。READMEは複数語検索、キーボード操作、最近使った絵文字、28言語の絵文字データセット、画像ベースのカスタム絵文字を機能として記載している。カスタム絵文字をステッカー素材として使う場合の個別の設定や利用条件は、このREADME抜粋では確認できない。

## 目的・背景

- 投稿者はオンライン画像編集UIを10個のオープンソース部品で構成したと述べ、このリポジトリを表情ステッカー欄の部品として紹介している。README上では、Reactアプリに組み込む絵文字ピッカーとして案内されている。

## 依存関係

- README記載の導入方法は `npm install emoji-picker-react`。React 16.8以降が必要。ビルドツールチェーンにはNode 18以降が必要と記載されている。

## 実行条件

- React 16.8以降、Node 18以降（ビルドツールチェーン）。READMEはReact 16.8〜19、SSR、React Server Components向けエントリ、TypeScript型を記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install emoji-picker-react` で導入し、`import EmojiPicker from 'emoji-picker-react'` として読み込む。Reactコンポーネント内に `<EmojiPicker onEmojiClick={(data) => console.log(data.emoji)} />` を置くと、選択した絵文字をコールバックで受け取れる。

## 変更履歴

- 2026-12-28: 初回登録
