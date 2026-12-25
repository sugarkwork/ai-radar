---
name: "Legofy"
genre: "link-asset"
url: "https://github.com/JuanPotato/Legofy"
repo: "JuanPotato/Legofy"
license: "MIT"
stars: 3173
language: "Python"
created: "2015-10-15"
updated: "2024-05-25"
forks: 195
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6611
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 依存関係・実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/awe0_io/status/2136432998702633302"]
fetched_at: "2026-12-25T22:21:47.037664+00:00"
---

# Legofy

## 出来ること

- 静止画またはGIFを、LEGOブロックで組み立てたような画像に変換する。ブロック数、ディザリング、色パレットを指定できる。

## 目的・背景

- 手元の画像をレゴ風の表現に加工するPythonプログラム。READMEには元画像と変換後の例が掲載されている。

## 依存関係

- Python。PythonモジュールはPillowとclickで、READMEによれば `pip install legofy` で自動的に導入される。ImageMagickは任意で、READMEでは推奨とされている。

## 実行条件

- README記載の導入方法は `pip install legofy` またはソースから `python setup.py install`。macOS、Linux、Windows向けのPillowトラブルシューティング案内がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Legofyのソフトウェアコード: MIT License (MIT)、版の番号記載なし。確認日: 2026-12-26.（出典: https://github.com/JuanPotato/Legofy/blob/master/LICENSE）
商用利用: Legofyのソフトウェアコード: 商用利用を含む利用・複製・変更・配布を許諾。配布する場合は著作権表示と許諾表示を含める条件がある。MIT文面は作品利用と素材再配布を個別には区別していない。確認日: 2026-12-26.（出典: https://github.com/JuanPotato/Legofy/blob/master/LICENSE）
クレジット表記: Legofyのソフトウェアコードを含む複製または相当部分の配布時に、著作権表示とMIT許諾表示を含める必要あり。READMEに別途クレジット掲載を求める記載は確認できず。確認日: 2026-12-26.（出典: https://github.com/JuanPotato/Legofy/blob/master/LICENSE）
対応ファイル形式: LegofyはPythonプログラム。READMEは入力として静止画像またはGIFを明記し、例としてimage.jpgを掲載。配布リポジトリにはsetup.py、requirements.txt、Pythonコードがある。対応する入力拡張子の網羅や出力形式・対応Python版は確認できず。確認日: 2026-12-26.（出典: https://github.com/JuanPotato/Legofy）

## 最短手順

- `pip install legofy` の後、`legofy [OPTIONS] IMAGE [OUTPUT]` を実行する。例: `legofy --palette solid image.jpg`。`--size` で長辺のブロック数、`--dither` でディザリング、`--palette` で `all` / `effects` / `mono` / `solid` / `transparent` を指定できる。

## 変更履歴

- 2026-12-25: 初回登録
