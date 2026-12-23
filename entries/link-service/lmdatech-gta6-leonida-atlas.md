---
name: "Leonida Atlas"
genre: "link-service"
url: "https://github.com/lmdatech/gta6-leonida-atlas"
repo: "lmdatech/gta6-leonida-atlas"
license: "AGPL-3.0"
stars: 37
language: "TypeScript"
created: "2026-09-05"
updated: "2026-12-23"
forks: 15
open_issues: 1
commits_30d: 21
commit_cadence: "daily"
commits_90d: 28
size_kb: 45665
archived: false
flags: ["unverified"]
risk_notes: "README内で掲載地点数が5,862件と3,437件の両方で示されており、数が一致しない。コミュニティによる再構成で、位置は概算、未知の場所は未知のままと説明されている。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/RoundtableSpace/status/2122929041724338312"]
fetched_at: "2026-12-23T17:37:19.845828+00:00"
---

# Leonida Atlas

## 出来ること

- READMEによると、Leonidaのコミュニティ再構成地図で公開地点を検索し、地域や地点の詳細、出典、概算のゲーム内座標を確認できる。お気に入り、コレクション、メモ、個人マーカーをブラウザー内に保存し、任意で3D再構成を探索できる。READMEは公開地点数を5,862件と記載する一方、冒頭の別記載では3,437件としており不一致がある。

## 目的・背景

- GTA VIのLeonidaに関するコミュニティ再構成を、検索・閲覧・個人用整理ができる地図として提供するファンプロジェクト。Rockstar GamesおよびTake-Two Interactiveとは無関係で、公式の承認を受けていないとREADMEに明記されている。

## 依存関係

- READMEの概要ではVite、React、TypeScript、Leaflet、Zustand、Dexie、Three.jsを使用。ローカル起動にはpnpm 10以上が必要と記載されている。

## 実行条件

- Node.js 22.13以降の22.x系、24.x、または26以上とpnpm 10以上。公開ビルドは環境変数、アカウント、データベースサーバー、CMS、外部地図プロバイダーなしで動作するとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のコマンドで起動する: `git clone https://github.com/lmdatech/gta6-leonida-atlas.git`、`cd gta6-leonida-atlas`、`pnpm install --frozen-lockfile`、`pnpm dev`。

## 変更履歴

- 2026-12-23: 初回登録
