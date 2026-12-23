---
name: "RoboParty RPO・RP1のマニピュレーション学習の仕組み - ヒューマノイドはどうやって物をつかみ、操作できるようになるのか"
genre: "3d-motion"
url: "https://note.com/npaka/n/n81728cc55f65"
published: "2026-11-17"
author: "npaka"
flags: []
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:49:44.139705+00:00"
---

# RoboParty RPO・RP1のマニピュレーション学習の仕組み - ヒューマノイドはどうやって物をつかみ、操作できるようになるのか

## テーマ

- RoboPartyのRPO・RP1に関連する物体操作学習を解説。RP Hand、I-BFM、Human-Humanoid-Tools、PredActor、INTACTの役割を整理し、I-BFMのシミュレーション環境構築と学習・評価の手順を紹介する。

## 著者の主張

- 著者は、物体操作には模倣学習、強化学習、動作追跡、世界モデルなどを用途に応じて組み合わせることが重要と説明する。I-BFMの箱の運搬・押し・蹴りを例に、Linux、Python 3.10、Git LFS、uv、MuJoCoを使う研究環境の構築方法を掲載している。リポジトリ取得後にGit LFSでデータを取得し、チェックポイントを復元してibfmディレクトリでuv syncを実行する。評価には各タスクのrun_interactive.shを使用し、H200向けの学習には./scripts/train_ibfm_h200.sh ibfm_reproductionを示す。

## 裏取り・注意点

- unverified。記事の手順の実用・再現性は未確認。公式I-BFM-Code READMEで環境要件、セットアップ、3タスクの評価コマンド、8枚のH200を使う学習設定を照合した。記事はRP1対応を予定段階と説明するが、確認時点のREADMEにはRP1用学習設定と起動手順が掲載されている。G1 Carry Boxの実機デプロイも掲載されているため、実機コードが一切ないとはいえない。RP1実機への適用や指先の汎用把持の成功率は確認できていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- npakaの記事 https://note.com/npaka/n/n81728cc55f65
I-BFM公式リポジトリ https://github.com/Roboparty/I-BFM-Code
Human-Humanoid-Tools公式資料 https://roboparty.com/documents/party-os?doc=hhtools&lang=en
INTACT公式資料 https://roboparty.com/documents/party-os?doc=intact&lang=en

## 変更履歴

- 2026-12-23: 初回登録
