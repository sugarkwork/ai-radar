---
name: "tinyantalya"
genre: "other"
url: "https://github.com/sonmez-baris/tinyantalya"
flags: ["unverified"]
risk_notes: "公開地図はGlobalBuildingAtlas由来データを含み、READMEは地図を非商用利用のみと説明している。リポジトリ内コードのMITライセンスとは別の条件。"
repo: "sonmez-baris/tinyantalya"
stars: 37
forks: 1
open_issues: 0
size_kb: 1023
language: "TypeScript"
created: "2026-12-28"
updated: "2026-12-30"
archived: false
license: "MIT"
commits_30d: 19
commits_90d: 19
commit_cadence: "weekly"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138304118733091171"]
fetched_at: "2026-12-31T03:57:53.515903+00:00"
---

# tinyantalya

## 出来ること

- Antalyaのアイソメトリック地図を表示し、検索、昼夜表示、ミニマップ、移動する交通・水面などを重ねる。フライト、レース、ドッグファイトのゲームも含む。

## 目的・背景

- READMEによると、地図はコードで描画され、ビューアは公開済みの昼夜タイルと画素ごとの高さデータを読み込む。地図そのものと、それを描画するエンジンはこのリポジトリには含まれない。

## 依存関係

- READMEはビューアがPixiJSを使うと説明している。

## 実行条件

- READMEによると、`npm run dev` と `npm run build` には `public/data/` に地図データが必要。`npm run check` は地図データなしで動作する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに記載された起動手順は、`public/data/` に地図データを用意して `npm run dev` を実行すること。地図データはリポジトリに含まれない。

## 変更履歴

- 2026-12-31: 初回登録
