---
name: "PixilUI Icons"
genre: "other"
url: "https://github.com/pixilui/pixilui-icons"
repo: "pixilui/pixilui-icons"
stars: 15
forks: 0
open_issues: 0
size_kb: 8242
language: "unknown"
created: "2026-12-22"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135925476384506110"]
fetched_at: "2026-12-24T04:19:14.212780+00:00"
---

# PixilUI Icons

## 出来ること

- READMEによると、AI製品向けを含む1,490個のアニメーション付きアイコンを提供する。各アイコンにCSSアニメーションを含み、hover・キーボードフォーカスや、周囲の要素に設定する属性で再生・状態表示・ループを制御できる。状態付きアイコンは84個で、そのうち24個はエージェントの実行過程向けと説明されている。

## 目的・背景

- AI製品のインターフェースで、処理中やツール呼び出しなどの状態をアイコンで表現するための素材集。作者は、アイコン内部のCSSで動きを実装し、アニメーションライブラリを追加せずに利用できると説明している。

## 依存関係

- READMEでは、npmパッケージ `@pixilui/icons` を使う方法を案内し、Framer Motionなどのアニメーションライブラリは不要としている。

## 実行条件

- READMEにはReact、Vue、Svelteの利用例と、単体SVGをHTMLに貼り付ける方法がある。利用者のシステムが動きを減らす設定の場合、アニメーションを止めて各状態の図形を表示すると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install @pixilui/icons` を実行し、README記載の個別パスからアイコンをimportする。例：Reactでは `import { IconCopyCheck } from "@pixilui/icons/react/copy-check";`。状態表示はアイコンを囲む要素に `data-state` や `data-working` などを設定する。

## 変更履歴

- 2026-12-24: 初回登録
