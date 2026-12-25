---
name: "pixelsort"
genre: "link-asset"
url: "https://github.com/satyarth/pixelsort"
repo: "satyarth/pixelsort"
license: "MIT"
stars: 879
language: "Python"
created: "2015-02-03"
updated: "2026-09-03"
forks: 89
open_issues: 3
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1490
archived: false
flags: ["unverified"]
risk_notes: "投稿者による「無料」という説明は、このリポジトリのREADMEでは価格条件として確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136432998702633302"]
fetched_at: "2026-12-25T22:22:58.396159+00:00"
---

# pixelsort

## 出来ること

- 画像の画素を、明度・色相・彩度・RGB強度などでソートする。区間の作り方はランダム、エッジ検出、明度しきい値、波状、別画像からの指定などを選べる。角度、しきい値、ランダム性、マスク画像も設定可能。

## 目的・背景

- ピクセルソートによる画像表現を作るPythonツール。作者は写真から複数の効果を作る無料ツール群の一つとして紹介している。

## 依存関係

- READMEはPython 2と3の両方で動作するはずと記載し、Python 3を推奨している。パッケージ利用例ではPillowのImageを読み込んでいる。

## 実行条件

- コマンドラインでは `pip install pixelsort` の後に `python3 -m pixelsort 画像パス [options]` を実行する。READMEには依存パッケージのバージョンやOS条件の記載はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: pixelsort ソフトウェアのコードと付属ドキュメント。MIT License (MIT)。確認日: 2026-12-26。（出典: https://github.com/satyarth/pixelsort/blob/master/LICENSE）
商用利用: 対象: pixelsort ソフトウェア。MIT条文は使用・複製・改変・配布・サブライセンス・販売を許可し、著作権表示と許諾表示をコピーまたは実質的部分に含める条件を定める。コードを利用して作る作品への条件や、リポジトリ内の第三者素材への適用は、この確認範囲では明記なし。確認日: 2026-12-26。（出典: https://github.com/satyarth/pixelsort/blob/master/LICENSE）
クレジット表記: 対象: pixelsort ソフトウェアのコード。コピーまたは実質的部分に著作権表示とMIT許諾表示を含める必要あり。指定表示: “Copyright (c) 2015 satyarth (satyarth.me)” とMIT License本文。確認日: 2026-12-26。（出典: https://github.com/satyarth/pixelsort/blob/master/LICENSE）
対応ファイル形式: 不明（確認資料に明記なし）。

## 最短手順

- `pip install pixelsort` を実行し、`python3 -m pixelsort input.jpg -i edges -t .5` のように入力画像、区間方式、しきい値を指定する。出力先は `-o` で指定できる。

## 変更履歴

- 2026-12-25: 初回登録
