---
name: "RoboParty RPO・RP1の歩行学習の仕組み - 強化学習でヒューマノイドはどうやって歩けるようになるのか"
genre: "article"
url: "https://note.com/npaka/n/n3484f35a594a"
published: "2026-11-17"
flags: ["unverified"]
risk_notes: "公式資料と記事でタスク名の表記が異なる。現行READMEはRP1-Flat、公式RP1チュートリアルはRP1.3-Flatを使用する。対象版の環境一覧で確認が必要。学習時間や安定歩行の成功率は確認できない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/junya108/status/2122812072534892565"]
fetched_at: "2026-12-23T07:49:27.733396+00:00"
---

# RoboParty RPO・RP1の歩行学習の仕組み - 強化学習でヒューマノイドはどうやって歩けるようになるのか

## テーマ

- RPO・RP1の歩行学習を、報酬設計、観測と行動、PPO、シミュレーションの観点から解説する記事。公式READMEにはUbuntu 22.04 x64、Python 3.12、Isaac Lab 3.0.0 GAを前提とする構築手順がある。MJWarpが標準で、PhysXには別環境を使う。READMEの手順はリポジトリを再帰的にcloneし、隣にIsaac Lab v3.0.0を配置してuv sync --lockedを実行する流れ。学習例は `python robolab/scripts/rsl_rl/train.py --task=RP1-Flat --viz=none --logger=tensorboard --num_envs=4096`、再生例は `python robolab/scripts/rsl_rl/play.py --task=RP1-Flat --num_envs=1 --checkpoint=latest --viz=newton_gl`。

## 著者の主張

- 著者npakaは、速度追従や姿勢維持などの報酬を用いて歩行を学習する仕組みを説明する。Flat、Rough、AMP、BeyondMimic、Parkourの用途を紹介し、24軸版の観測・行動構成を例示している。旧RP1.3チュートリアルの4096環境、9001イテレーションは設定例として紹介されている。

## 裏取り・注意点

- 公式READMEはRPOとRP1の学習・評価・出力、AMP、BeyondMimic、Parkourを記載する。RP1-は28自由度のFlat/Rough、RP1_24DoF-は24自由度用と説明しており、記事の24軸の説明を全構成に適用できない。公式チュートリアルも観測履歴と関節数の整合確認を求める。READMEの環境要件はUbuntu向けで、他OSの対応や記事の利用条件・ライセンスは同READMEでは確認できない。手順の実用性と再現性は未確認。著者の説明と公式資料の記載を照合した範囲であり、学習結果の独立実測は行っていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事 https://note.com/npaka/n/n3484f35a594a
公式README https://github.com/Roboparty/roboparty_train
公式学習資料 https://roboparty.com/documents/roboto-01?doc=training%2Findex&lang=en
公式評価資料 https://roboparty.com/documents/roboto-01?doc=training%2Fexport&lang=en

## 変更履歴

- 2026-12-23: 初回登録
