---
name: "ship-gen"
genre: "other"
url: "https://github.com/pradvan/ship-gen"
repo: "pradvan/ship-gen"
license: "MIT"
language: "JavaScript"
stars: 5
forks: 0
open_issues: 0
size_kb: 23295
created: "2026-12-09"
updated: "2026-12-24"
archived: false
commits_30d: 49
commits_90d: 49
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2133728957065289892"]
fetched_at: "2026-12-24T19:57:42.403849+00:00"
---

# ship-gen

## 出来ること

- seedからピクセルアートの宇宙船を生成し、船体・内部の部屋・フレームを持つデータを扱う。READMEには、被弾で船体から部屋、フレームへ損傷が進み、部屋の空気や火災にも影響し、切り離された部分が破片になる例が記載されている。

## 目的・背景

- READMEでは、ゲームにコピーして組み込める、依存関係のない宇宙船生成キットとして説明されている。

## 依存関係

- READMEによると、ゲームへの組み込みは `bundle/ship-gen.mjs` または `bundle/ship-gen.js` をコピーして使う方式で、インストール不要。開発用のシート生成とバンドルには node-canvas と esbuild が必要と記載されている。

## 実行条件

- READMEでは、Node.js 20以降およびブラウザーで動作すると説明されている。`playground.html` はディスクから直接開ける。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、`bundle/ship-gen.mjs` から `buildShip` を読み込み、`buildShip({ type: "corvette", faction: "pirates", seed: 7 })` で生成する。損傷処理には `land` と `stepDamage`、船体表示には `peel` と `project` を使う例がある。

## 変更履歴

- 2026-12-24: 初回登録
