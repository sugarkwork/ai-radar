---
name: "KinQiMen（堅奇門）"
genre: "other"
url: "https://github.com/kentang2017/kinqimen"
repo: "kentang2017/kinqimen"
license: "unknown"
stars: 201
language: "Python"
created: "2020-01-12"
updated: "2026-10-14"
forks: 66
open_issues: 25
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1565
archived: false
flags: ["unverified"]
risk_notes: "READMEは機能や予測用途を説明しているが、計算の正確性や予測効果は独立に確認されていない。実行条件・依存関係のREADME記載は一部のみで、対応するPython版や依存バージョンは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/bkdgiffug/status/2132914589386031405"]
fetched_at: "2026-12-26T09:13:35.824427+00:00"
---

# KinQiMen（堅奇門）

## 出来ること

- READMEでは、時家奇門、刻家奇門、金函玉鏡の日家奇門、および時家と金函玉鏡を組み合わせた排盤機能を案内している。Streamlitの対話式Web排盤も紹介されている。これらはREADME上の機能説明であり、計算精度や占断の有効性を示す独立検証ではない。

## 目的・背景

- READMEは、奇門遁甲の盤をPythonで計算・表示するプロジェクトとして説明している。元投稿では古代三式のPython排盤庫と紹介されているが、READMEで確認できる対象は奇門遁甲である。

## 依存関係

- READMEの依存套件欄には、sxtwl（中国暦・節気計算）、kinliuren（大六壬排盤）、streamlit（Web UI）、pendulum（タイムゾーン処理）が挙げられている。インストール例では `pip install sxtwl` と `pip install kinqimen` を示す。依存バージョンや全依存関係はREADME記載から確認できない。

## 実行条件

- READMEにはPython版バッジとpipによるインストール例があるが、対応Pythonバージョンの具体的な範囲は本文中で確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では `from kinqimen import kinqimen` で読み込み、年月日時分を指定して `kinqimen.Qimen(year, month, day, hour, minute)` を作成する。時家奇門は `.pan(1)`（拆補法）または `.pan(2)`（置閏法）、刻家奇門は `.pan_minute(2)`、金函玉鏡の日家奇門は `.gpan()`、総合盤は `.overall()` を呼び出す。README記載の手順であり、ここでは実行確認していない。

## 変更履歴

- 2026-12-26: 初回登録
