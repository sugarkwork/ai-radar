---
name: "use-stick-to-bottom"
genre: "other"
url: "https://github.com/stackblitz-labs/use-stick-to-bottom"
repo: "stackblitz-labs/use-stick-to-bottom"
license: "MIT"
stars: 795
language: "TypeScript"
created: "2024-09-07"
updated: "2026-06-04"
forks: 62
open_issues: 25
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 220
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136417633658642618"]
fetched_at: "2026-12-26T00:01:15.079592+00:00"
---

# use-stick-to-bottom

## 出来ること

- READMEでは、React用のフックとコンポーネントでスクロールコンテナを末尾に追従させ、新しい内容の追加や内容のサイズ変更に合わせて表示位置を保つと説明している。上方向へのユーザースクロールで追従を解除できる。コンポーネントでは `isAtBottom` と `scrollToBottom` を利用でき、フックでは `scrollRef` と `contentRef` を設定する例がある。

## 目的・背景

- AIチャットのように内容が逐次追加される画面を想定したReact用ライブラリ。READMEは、サイズが変化するコンテンツに対応するため、独自のスムーズスクロール処理を使うと説明している。

## 依存関係

- READMEには zero-dependency と記載されている。

## 実行条件

- React用。READMEには `ResizeObserver` APIを使うとある。具体的なReact対応版、ブラウザーの対応範囲やバージョン条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install use-stick-to-bottom` で導入する。`StickToBottom` コンポーネントと `StickToBottom.Content` で内容を囲むか、`useStickToBottom` フックから `scrollRef` と `contentRef` を取得してスクロール領域と内容要素に設定する。

## 変更履歴

- 2026-12-26: 初回登録
