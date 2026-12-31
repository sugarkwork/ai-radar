---
name: "MERIDIAN LINE"
genre: "other"
url: "https://github.com/bop-del/meridian-line"
repo: "bop-del/meridian-line"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-09-29"
updated: "2026-10-01"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 12246
archived: false
flags: ["unverified"]
risk_notes: "投稿が紹介する16作品一覧と数値変更例は、対象リポジトリのREADMEから確認できない。README本文が途中で切れているため、末尾に続く仕様は未確認。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:15:00.293006+00:00"
---

# MERIDIAN LINE

## 出来ること

- READMEでは、three.js (r170) と Vite で作られたブラウザ向けのレール式3D宇宙シューティングゲームと説明されている。3つのレベル、各レベルの複数段階ボス戦、ロックオン攻撃、パルス爆弾、回避ロール、ブースト・ブレーキ、3段階の難易度、ゲームパッド操作、横向きスマートフォン操作を記載。形状・テクスチャ・音楽・効果音はコードで生成し、ゲーム本体はモデル・テクスチャ・音声ファイルを読み込まないとしている。

## 目的・背景

- READMEの説明では、ブラウザで遊べるオリジナルのレール式3D宇宙シューティングゲーム。

## 依存関係

- READMEに明記された構成要素はthree.js (r170) と Vite。ローカル実行・ビルドにはNode.js 20.11以上が必要で、CIではNode.js 22を使用。tools内のテストツールはpuppeteer-coreを使い、Node.js 22.12以上が必要とされる。

## 実行条件

- ブラウザで公開版をプレイできる。ローカルでは `npm install` 後、`npm run dev` で開発サーバー、`npm run build` で本番バンドルを作成し、`npm run preview` で配信する手順をREADMEに記載。READMEはNode.js 20.11以上を要求している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公開版を開く: https://bop-del.github.io/meridian-line/ 。ローカルで動かす場合はNode.js 20.11以上を用意し、リポジトリで `npm install`、続けて `npm run dev` を実行する。README記載の操作はキーボード、ゲームパッド、横向きスマートフォンに対応。

## 変更履歴

- 2026-12-31: 初回登録
