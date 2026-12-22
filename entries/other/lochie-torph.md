---
name: "Torph"
genre: "other"
url: "https://github.com/lochie/torph"
repo: "lochie/torph"
license: "MIT"
stars: 1672
language: "TypeScript"
created: "2025-09-20"
updated: "2026-12-04"
forks: 36
open_issues: 41
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 18
size_kb: 3872
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135466152302350690"]
fetched_at: "2026-12-22T22:47:24.807959+00:00"
---

# Torph

## 出来ること

- 依存関係なしのテキストモーフィング部品。READMEではReact、Vue、Svelte、vanilla JavaScript向けと説明されている。React例では、数値を位取りに沿ってアニメーションし、`cursorIndex`を渡した入力欄では文字位置で対応付ける。プラグインで単語単位の切り替えや文字単位のスクランブル、`ease`へのパラメーター指定による物理ベースのスプリングイージングも案内されている。

## 目的・背景

- テキストの変化にアニメーションを付けるためのライブラリ。投稿はタイポグラフィやアニメーション見出し、インタラクティブなテキスト効果向けとして紹介している。

## 依存関係

- READMEは「Dependency-free」と説明している。

## 実行条件

- READMEにはReact・Vue・Svelte・vanilla JavaScript対応とある。提示された導入例は`pnpm i torph`、React利用例は`torph/react`から`TextMorph`をimportする形式。各フレームワークの版要件や対応ブラウザーは、添付READMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドを実行する。
```shell
pnpm i torph
```
Reactでは`TextMorph`をimportして表示する。
```tsx
import { TextMorph } from "torph/react";

<TextMorph>Hello world</TextMorph>;
```


## 変更履歴

- 2026-12-22: 初回登録
