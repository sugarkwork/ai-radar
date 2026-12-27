---
name: "Fly around Bangkok, or your own city"
genre: "3d-motion"
url: "https://github.com/pk-code-pk/flyaroundbkk"
repo: "pk-code-pk/flyaroundbkk"
license: "MIT"
stars: 68
language: "JavaScript"
created: "2026-12-25"
updated: "2026-12-27"
forks: 21
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 1247720
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、バンコクの地表画像はMaxar Open Data由来で商用利用不可、地図データはOpenStreetMap contributorsのODbLで、ページ上にクレジットが必要。DATA.mdの内容は未確認のため、個別データの条件やクレジット表記の詳細は不明。投稿者が述べるロッテルダム生成時間・仕上がりは独立確認していない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RoundtableSpace/status/2136971571491401738"]
fetched_at: "2026-12-27T11:29:10.201657+00:00"
---

# Fly around Bangkok, or your own city

## 出来ること

- ブラウザー上で3D都市を表示し、飛行視点で移動できる。READMEでは、パイプラインが都市ごとの建物・高さ・道路・水域・樹木を用意し、エンジンがファサード、交通、人、船、天候、光を加えると説明している。バンコクには手作業で作った地区やランドマーク等も含まれる。他都市は生成直後には同種の手作業パーツを持たず、追加可能。

## 目的・背景

- バンコクの3D都市を飛行視点で体験できるプロジェクトと、別の都市を作成するツールを提供する。READMEは平坦な都市を選ぶよう案内し、地面に丘陵がないためサンフランシスコやリオは不自然に見えると説明している。

## 依存関係

- ブラウザー表示はNode.js 20.11以上、plain JavaScript、three.jsを使用。都市生成にはPython 3.12以上と`pipeline/requirements.txt`記載のパッケージが必要。READMEはアカウントやキーは不要としている。

## 実行条件

- README記載の基本起動手順は、リポジトリをcloneし、プロジェクト内で`npm start`を実行してブラウザーで開く。独自都市を生成する場合は依存パッケージをインストールし、例として`python pipeline/init.py "Miami" --lat 25.77 --lon -80.19 --size 10`、続けて`python pipeline/build.py --replace`を実行し、`npm start`で起動する。`--replace`は`data/`内の既存都市データを置き換える。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: リポジトリ内のコード。MIT License（版の明記なし）。データ素材はコードのMIT条件とは別で、DATA.mdに素材ごとの条件が記載されています。確認日: 2026-12-27。（出典: https://github.com/pk-code-pk/flyaroundbkk/blob/main/LICENSE）
商用利用: 対象: コードはMIT Licenseにより商用利用可（著作権表示と許諾表示をコピーまたは実質的部分に含める条件）。リポジトリ同梱データには個別条件があり、バンコクの地表画像は商用利用不可。作品利用と素材再配布の条件は素材ごとに確認が必要です。確認日: 2026-12-27。（出典: https://github.com/pk-code-pk/flyaroundbkk/blob/main/DATA.md）
クレジット表記: READMEはページ上にクレジットを残すよう記載。指定表記の詳細はDATA.md未確認のため不明。（出典: https://github.com/pk-code-pk/flyaroundbkk）
対応ファイル形式: 対象: 配布物はWebアプリのソースコード。READMEで plain JavaScript と説明され、リポジトリのファイル一覧には .js、.css、.html、.json、.jsonc、.md、.jpg、.mp4 などが明記されています。ビルド後は静的ホスティング用の dist/ が生成されます。確認日: 2026-12-27。（出典: https://github.com/pk-code-pk/flyaroundbkk）

## 最短手順

- 1. Node.js 20.11以上を用意してリポジトリをclone。2. `npm start`を実行し、ブラウザーで表示する。独自都市を作る場合はPython 3.12以上を用意し、`pip install -r pipeline/requirements.txt`、都市名・座標・サイズを指定した`pipeline/init.py`、`python pipeline/build.py --replace`の順に実行してから起動する。Claude Code用のskillもREADMEから案内されているが、skill本文の手順は今回の資料に含まれていない。

## 変更履歴

- 2026-12-27: 初回登録
