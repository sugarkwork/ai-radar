---
name: "Popmotion"
genre: "3d-motion"
url: "https://github.com/Popmotion/popmotion"
repo: "Popmotion/popmotion"
license: "unknown"
stars: 20170
language: "JavaScript"
created: "2014-08-17"
updated: "2024-03-12"
forks: 664
open_issues: 50
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 50094
archived: false
flags: ["unverified"]
risk_notes: "READMEからは対応OSと必要な実行環境のバージョンを確認できない。ライセンスも提供データでは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-12"
first_seen: "2026-12-12"
sources: ["https://x.com/0xclayo/status/2119392561903145444"]
fetched_at: "2026-12-12T07:40:39.425760+00:00"
---

# Popmotion

## 出来ること

- 数値や文字列をキーフレームまたはスプリングでアニメーションさせるJavaScriptライブラリ。READMEでは色や複雑な文字列も扱えると説明されている。

## 目的・背景

- READMEはPopmotionを、JavaScript環境で合成・移植できる低レベルのアニメーションツールボックスとして説明している。

## 依存関係

- READMEに記載された導入コマンドは `npm install popmotion`。別途必要な依存パッケージの記載は確認できない。

## 実行条件

- READMEには対応OSやJavaScript実行環境のバージョン指定が見当たらない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `npm install popmotion` で導入し、`import { animate } from "popmotion"` として読み込む。`animate({ from: 0, to: 100, onUpdate: latest => console.log(latest) })` のように呼び出す。

## 変更履歴

- 2026-12-12: 初回登録
