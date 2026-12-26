---
name: "Sprite Style Transfer"
genre: "agent-framework"
url: "https://github.com/hunmer/sprite-style-transfer"
repo: "hunmer/sprite-style-transfer"
license: "unknown"
stars: 74
language: "Python"
created: "2026-12-05"
updated: "2026-12-05"
forks: 4
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 2266
archived: false
flags: ["unverified"]
risk_notes: "READMEの「11種全通過」やモデル比較、精度に関する記述は作者による報告で、独立検証は確認できていない。GitHub API上のライセンス情報はunknownだが、README末尾にはMITと記載されているため、リポジトリのライセンス登録状況は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2132309350781948362"]
fetched_at: "2026-12-26T20:38:56.249526+00:00"
---

# Sprite Style Transfer

## 出来ること

- 既存の複数キャラクター入りスプライトシートを画風参照に使い、キャラクター画像をその画風へ移す手順を提供する。READMEでは、空き枠を使う方法と、既存キャラクターの輪郭・平塗り色をガイドにする方法を説明している。画像の前処理、生成、枠の切り抜き、透明PNG化を行うスクリプトとプロンプトテンプレートが含まれる。オプションの4列方式では、生成した部品表から個別パーツPNGを切り出す手順も記載されている。

## 目的・背景

- READMEは、頭身差や元絵の細部が画風移行を難しくする課題に対し、2段階の頭身調整、多数の参照キャラクターを含むシート、必要に応じた2回目の生成を使う方法を説明している。これらの効果やモデル比較はREADMEに掲載された作者の評価・報告であり、独立検証済みとは確認できない。

## 依存関係

- README記載では、Python 3.8以上、Pillow、NumPyを使用する。既定の生成経路はLibTV CLI（libtv）で、利用時はログインとプロジェクト選択を行う手順が示されている。libtvがない場合は、外部の生画像生成手段を使い、付属スクリプトで前処理や切り抜きを行う方法も説明されている。

## 実行条件

- READMEの例はPowerShellで実行し、プロジェクトルートからスクリプトを呼び出す。Antigravity / Agent Skillとして使う場合の配置先も記載されている。生画像生成には既定でLibTV CLIと対象プロジェクトの設定が必要だが、前処理・枠作成・切り抜き用スクリプトとテンプレートはlibtvに依存しないとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pip install pillow numpy`で依存パッケージを用意する。
2. `make_slot_ref.py`に参照シート、行列数、対象枠などを指定して空き枠画像を作る。
3. `generate.ps1`をtwo-stageモードで実行し、キャラクター画像と参照画像を渡して生成する。READMEの例では`-Passes 2`も指定している。
4. `extract_slot.py`に生成画像と枠メタデータを渡し、透明PNGとプレビューを出力する。

READMEには、部品分割を使う場合の別手順も掲載されている。

## 変更履歴

- 2026-12-26: 初回登録
