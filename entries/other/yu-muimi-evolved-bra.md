---
name: "evolved-bra"
genre: "other"
url: "https://github.com/Yu-muimi/evolved-bra"
repo: "Yu-muimi/evolved-bra"
license: "MIT"
stars: 159
language: "Python"
created: "2026-12-28"
updated: "2026-12-31"
forks: 20
open_issues: 1
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 12172
archived: false
flags: ["unverified"]
risk_notes: "READMEで確認した環境はWindows 11、Python 3.10、NVIDIA GPU。Linuxは未検証。数値は計算結果であり、人が着用して測定した値ではない。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/studio_yebisu/status/2137757544055726553"]
fetched_at: "2027-01-01T04:16:40.826774+00:00"
---

# evolved-bra

## 出来ること

- 胸の揺れを有限要素法で計算し、揺れと負荷を抑えつつ体を締め付けにくいブラの型を、進化計算と機械学習で探索する。結果の立体表示、結果表の再計算、自分の条件での探索用コマンドをREADMEに掲載。V2では複数サイズの体を扱う別プログラムも案内されている。

## 目的・背景

- 作者は胸部の有限要素解析に関するX投稿を着想源として挙げ、一部の組織特性の値も参考にしたと説明。プログラムは独自に書いたもので、元投稿者はリポジトリに関与していない。README記載の比較値はシミュレーション結果で、着用者による実測ではない。

## 依存関係

- READMEには `pip install -r requirements.txt` の手順がある。依存パッケージの内訳は添付READMEに記載がない。体形データ作成用の `body_shape.py` には、別途MakeHumanのデータが必要と記載。

## 実行条件

- README記載の必要環境はNVIDIA GPU、Python 3.10、表示用ブラウザ。作者が確認したOSはWindows 11で、Linuxは未検証。GPUがなくても同梱の「走る」の立体表示と `test_evolve.py` は可能とされる。RTX 4070 SUPERでの所要時間例もREADMEにあるが、環境差で結果が変わる可能性が説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/Yu-muimi/evolved-bra.git`、`cd evolved-bra`、`python -m venv .venv`、仮想環境を有効化し、`pip install -r requirements.txt`。立体表示は `python serve.py`、結果表の再計算は `python export.py`、スポーツブラ探索は `python evolve.py sports`、通常ブラ探索は `python evolve.py regular`。

## 変更履歴

- 2027-01-01: 初回登録
