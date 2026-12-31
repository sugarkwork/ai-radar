---
name: "Volta"
genre: "other"
url: "https://github.com/jcllobet/volta"
repo: "jcllobet/volta"
license: "MIT"
stars: 113
language: "JavaScript"
created: "2026-12-26"
updated: "2026-12-31"
forks: 27
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 812149
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べる開発費・トークン消費量、および聖家堂モデルのポリゴン数は、提供されたREADMEでは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/Jackmudr/status/2138266584204681692"]
fetched_at: "2026-12-31T08:20:26.545674+00:00"
---

# Volta

## 出来ること

- 公開記録からバルセロナの街区を構築し、Three.jsでブラウザー上に描画するオープンワールドゲーム。自転車・徒歩・ハト飛行・地下鉄などで街を移動できる。READMEによると街を593セルに分け、プレイヤー周辺の5×5セルを構築し、127のランドマークには個別モデルがある。

## 目的・背景

- バルセロナの公開データを街の形状や施設に反映し、ブラウザーで探索できるゲームにする。READMEは、OpenStreetMapの道路、スペイン地籍の建物フットプリント、市の樹木・店舗・自転車ドック記録を地図ツールで組み合わせると説明している。

## 依存関係

- Node.js 22.12以降。READMEのローカル起動手順では、リポジトリ内の都市データを使い、地図のダウンロードやAPIキーは不要。

## 実行条件

- READMEではデスクトップ向けとして案内され、スマートフォン・タブレットでは街の構築時にメモリ不足になる理由を説明したページへ案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.12以降を用意し、`git clone https://github.com/jcllobet/volta.git`、`cd volta`、`npm ci`、`npm run dev`を実行して、READMEに記載されたローカルアドレスをブラウザーで開く。

## 変更履歴

- 2026-12-31: 初回登録
