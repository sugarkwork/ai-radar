---
name: "zundo"
genre: "other"
url: "https://github.com/charkour/zundo"
repo: "charkour/zundo"
license: "MIT"
stars: 905
language: "TypeScript"
created: "2021-04-02"
updated: "2026-01-30"
forks: 30
open_issues: 24
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3034
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・実行条件。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/awe0_io/status/2136684964125241642"]
fetched_at: "2026-12-26T10:12:03.137319+00:00"
---

# zundo

## 出来ること

- Zustandのストアに`temporal`ミドルウェアを追加し、undo、redo、履歴消去を使える。履歴に含める状態の選択、保存件数の上限、状態比較関数などを設定できる。

## 目的・背景

- 複雑なアプリケーションの状態管理にundo/redo機能を加えるためのミドルウェアとして、作者がREADMEで紹介している。

## 依存関係

- READMEの導入例は`zustand`と`zundo`をnpmでインストールする。Reactで履歴状態を購読する例では`zustand/traditional`も使用している。

## 実行条件

- READMEにはNode.js 16以上が必要とある。TypeScript利用時はzustand v4.2.0以上またはv5、JavaScript利用時はzustand v4.0.0以上が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm i zustand zundo`で導入する。2. `create`で作るZustandストアを`temporal((set) => ({ ... }))`で包む。3. `useStoreWithUndo.temporal.getState()`から`undo`、`redo`、`clear`を取得して呼び出す。履歴対象を絞る場合は`partialize`、保存件数を制限する場合は`limit`を指定する。

## 変更履歴

- 2026-12-26: 初回登録
