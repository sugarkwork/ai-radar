---
name: "Unfolding Robotics: Open-Source Shirt Folding from Data to Deployment"
genre: "article"
url: "https://huggingface.co/spaces/lerobot/robot-folding"
published: "2026-12-21"
author: "Pepijn KooijmansほかLeRobot開発チーム"
flags: ["unverified"]
risk_notes: "成功率や高速化は著者らの実験報告。実機での実用性・再現性は未確認。成功率90%は難度の異なる各10回、計20回の評価を合算した値で、乱雑な状態からの折り畳み単独では80%。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/OLDPANN/status/2135548059451097175"]
fetched_at: "2026-12-23T22:11:45.330550+00:00"
---

# Unfolding Robotics: Open-Source Shirt Folding from Data to Deployment

## テーマ

- LeRobot v0.5.1を用いた双腕ロボットのTシャツ折り畳み。OpenArm、3台のRGBカメラ、関節角を使い、遠隔操作による実演収集からπ0／π0.5の学習、実機評価までを解説する。記事には対話型の実験比較と関連資料へのリンクがある。

記事の手順では、まず折り方を統一し、対象物・背景ごとに30〜50件の良質な実演を収集する。SARMで進捗を採点し、RABCによる重み付けと相対行動表現を使って学習する。推論時にはRTCと行動補間を設定し、失敗例を動画で確認してDAggerによる修正データ収集につなげる。

## 著者の主張

- 著者らは5,688件、約131時間の実演を収集し、既存の良質な実演と追加収集分から1,200件の高品質データセットを作成したと報告する。全量学習ではπ0が40%、π0.5が20%。高品質データで相対行動とRABCを組み合わせて微調整した実験2.5では、総成功率90%、平置き100%、乱雑な状態80%だったという。

推論ではRTCが同期推論に比べ少なくとも2倍高速だったと報告する。行動出力を30 Hzから90 Hzに補間する設定も掲載している。

## 裏取り・注意点

- 指定されたSpaceは公式ブログが対話型版としてリンクするページ。ブログに公開日、実験表、手順、関連モデル・データセットへのリンクが掲載されている。

公開手順にはRTC実行例として `examples/rtc/eval_with_real_robot.py`、`--robot.type=bi_openarm_follower`、`--rtc.enabled=true`、`--rtc.execution_horizon=20`、`--interpolation_multiplier=3` が示される。相対行動についてはデータセット統計を再計算し、`--policy.use_relative_actions=true` を指定して学習する例がある。実機構成と学習済みチェックポイントに合わせた設定が必要。

20回の評価は各難度10回。著者は信頼区間の幅にも言及している。DAgger単独の効果は分離評価していない。ミラー拡張の5%という結果も当該実験条件での報告。独立した実機試験やコード実行は行っていない。元投稿の「9/2校訂」は確認した記事では裏付けられなかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 対話型記事：https://huggingface.co/spaces/lerobot/robot-folding
公式ブログ本文・公開日・実験表・手順：https://huggingface.co/blog/lerobot/robot-folding
記事掲載の最終モデル：https://huggingface.co/lerobot-data-collection/folding_final
高品質データセット：https://huggingface.co/datasets/lerobot/high_quality_folding

## 変更履歴

- 2026-12-23: 初回登録
