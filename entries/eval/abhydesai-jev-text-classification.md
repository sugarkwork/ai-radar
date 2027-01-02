---
name: "Jev text classification benchmark"
genre: "eval"
url: "https://github.com/abhydesai/jev-text-classification"
repo: "abhydesai/jev-text-classification"
license: "MIT"
language: "Python"
created: "2026-12-04"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 25
commit_cadence: "daily"
commits_90d: 25
size_kb: 594
archived: false
flags: ["unverified"]
risk_notes: "README記載の精度・速度・費用はリポジトリ作者の報告で、独立検証ではない。費用はOpenRouterが2026年12月に報告した値。"
stars: 1
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/GitTrend0x/status/2130293911742480675"]
fetched_at: "2027-01-02T02:03:45.922980+00:00"
---

# Jev text classification benchmark

## 出来ること

- READMEでは、Jevとチャットモデル2種、fine-tuned DistilBERTを3つの公開テキスト分類データセットで比較する。Nano-Jevの2チェックポイントも比較し、新しいデータセットをフォルダ1つとschemaファイル1つで追加できる構成としている。

## 目的・背景

- Jevの分類性能を、学習データなしの利用条件で他モデルと比較し、独立プロジェクトのNano-Jevが同様の分類に使えるかも調べる。README掲載のスコアや費用は作者による実行結果。

## 依存関係

- README記載の手順ではuvを使うか、requirements.txtをインストールする。Jevおよびチャットモデルの実行にはOpenRouter APIキーが必要。Nano-Jevの計測欄にはnano-jev 1.0.1、torch 2.16.0、transformers 5.27.1とある。

## 実行条件

- READMEはApple M5 Pro、8スレッドでのNano-Jev計測を報告し、モデル読み込みと初回の未計測呼び出しを時間に含めないとしている。これは報告された計測環境であり、他環境での実行条件や結果は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの再現手順は、uvをインストールし、Jevとチャットモデルを使う場合は.env.exampleを.envへコピーしてOpenRouterキーを設定、続いてリポジトリ直下から `uv run prepare_datasets.py` を実行してデータセットを取得する。残りの数値再現コマンドはREADMEのUsage節を参照。

## 変更履歴

- 2027-01-02: 初回登録
