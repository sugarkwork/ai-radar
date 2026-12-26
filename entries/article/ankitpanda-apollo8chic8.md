---
name: "Apollo 8 CHIC-8 photo timing reconstruction"
genre: "article"
url: "https://github.com/ankitpanda/Apollo8CHIC8"
repo: "ankitpanda/Apollo8CHIC8"
license: "unknown"
stars: 3
language: "Python"
created: "2026-12-23"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 12987
archived: false
flags: ["unverified"]
risk_notes: "README内の独立再構成では撮影時刻を07:30:24 UTCと報告し、著者の記事値07:30:17 UTCとの違いも示している。時刻推定はモデル設定に敏感で、識別自体は未確定。記載された解析結果はリポジトリ作者の報告であり、こちらで独立実行・検証していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/NFT_Chen/status/2136645190689644850"]
fetched_at: "2026-12-26T05:55:17.919887+00:00"
---

# Apollo 8 CHIC-8 photo timing reconstruction

## 出来ること

- Apollo 8の写真AS08-16-2650に見える光点について、湖の位置と地球の明暗境界を照合して撮影時刻を推定し、複数のモデル設定で推定のばらつきを調べる。3枚のスキャンの位置合わせと局所コントラストの比較も扱う。READMEは、光点を位置合わせや時刻推定の制約に使っていないと説明している。

## 目的・背景

- 1968年12月27日の中国・ロプノールでの大気圏核実験と、同日にApollo 8乗組員が撮影した地球画像に写る小さな光点との関連を検討する資料。READMEは「写真は核実験と矛盾しないが、同定は未確定」とし、写真からフラッシュ継続時間や因果関係の確率は得られないと記している。

## 依存関係

- Python解析はNumPyとPillowを必要とする。記録された環境はPython 3.12。図の任意ビルドにはNode.jsと@napi-rs/canvas 0.1.100が記載されている。

## 実行条件

- READMEによると、JPEG 4枚、Pythonファイル7本、ランドマーク座標、数値参照出力、図9点を含み、NumPyとPillowを導入すればオフラインで計算できる。仮想環境を作成し、requirements.txtをインストールしてリポジトリルートから各スクリプトを実行する手順が掲載されている。画像が欠けている場合はfetch_scans.pyで取得できるとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 記事の集約誤差曲線と288件の推定値を確認する場合は、リポジトリを取得・展開し、ルートで `python profile_check.py` を実行する。スキャンから再現する場合は、仮想環境を作成して有効化し、`python -m pip install -r requirements.txt`、`python fetch_scans.py --check`、`python timing.py`、`python compare_frames.py`、`python context.py`、`python verify.py`、`python profile_check.py results/profile.csv` の順に実行する。READMEは結果確認に `results/summary.txt` を案内している。

## 変更履歴

- 2026-12-26: 初回登録
