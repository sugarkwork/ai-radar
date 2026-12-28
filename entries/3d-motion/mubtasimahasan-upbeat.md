---
name: "UpBeat"
genre: "3d-motion"
url: "https://github.com/mubtasimahasan/UpBeat"
repo: "mubtasimahasan/UpBeat"
license: "unknown"
flags: ["unverified"]
risk_notes: "動作・再現性は独立確認していない。README記載の環境条件はPython 3.10とCUDA GPU。データ準備にはEmbody 3Dへのアクセスが必要とされ、約230 GBのデータ一式が記載されている。ライセンスはGitHub取得情報でunknown。入力READMEはBEAT2節の途中で終わっており、その後の記載は確認できない。 GitHub APIでライセンスを確認できていません。"
stars: 1
forks: 0
open_issues: 0
size_kb: 24169
language: "Python"
created: "2026-11-23"
updated: "2026-12-18"
archived: false
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130875159187976623"]
fetched_at: "2026-12-28T06:05:42.454423+00:00"
---

# UpBeat

## 出来ること

- READMEによると、音声から全身SMPL-Xモーションを生成するオンラインモデル、E3D-Online評価ベンチマーク、出力が未来の音声に依存する範囲を調べるlook-ahead監査ツールを含む。監査ツールは任意のシステムを同じseedで実行し、指定時刻以降の音声をノイズに置き換えた場合に出力が変化する最初のフレームを調べる。

## 目的・背景

- ストリーミング音声からのモーション生成で、出力がまだ聞いていない未来の音声を利用していないかを監査する目的。READMEは、全窓正規化の玩具例で約6.9秒のlook-aheadが検出されたと説明している。この数値はREADME記載の例であり、独立に再現確認していない。

## 依存関係

- README記載ではHuBERT-large（facebook/hubert-large）をtransformersが初回利用時にダウンロードする。jerkおよびjoint指標にはSMPL-Xモデルファイルが必要。学習・データ準備にはEmbody 3Dの音声・SMPL-Xデータが必要で、ページからアクセスを申請するとされている。

## 実行条件

- README記載の環境条件はPython 3.10とCUDA GPU。依存パッケージは `pip install -r requirements.txt` で導入する手順。実機での実行は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- look-ahead監査は `from audit.lookahead_audit import audit` として読み込み、`audit(run, wavs, sr=16000, fps=15, cuts=(3.0, 5.0, 7.0), seed=0)` を実行する。READMEでは `run(wav, sr, seed)` が出力フレームを返す関数として示されている。CLIの玩具例は `python audit/lookahead_audit.py`。

## 変更履歴

- 2026-12-28: 初回登録
