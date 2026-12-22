---
name: "ToddlerBot"
genre: "other"
url: "https://github.com/hshi74/toddlerbot"
repo: "hshi74/toddlerbot"
license: "MIT"
stars: 823
language: "Python"
created: "2025-02-03"
updated: "2026-11-16"
forks: 105
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 400306
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明と手順を掲載しています。実機での動作や再現性は独立に確認していません。コードはMITライセンスですが、ロボット設計データはCC BY-NC-SA 4.0で、非商用利用の条件があります。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:32:50.436029+00:00"
---

# ToddlerBot

## 出来ること

- READMEによると、ToddlerBotは低コストのオープンソース人型ロボット基盤で、ロボット工学とAIのポリシー学習研究を想定しています。コードベースには低レベル制御、強化学習・DP訓練、実機展開が含まれると説明されています。

## 目的・背景

- ロボットの全身移動や操作の研究に使える、人型ロボットのハードウェア・ソフトウェア基盤として公開されています。READMEは、複数技能の全身移動システムが多様な障害物を越えることを説明しています。これらはREADME記載の機能説明であり、独立した実機評価ではありません。

## 依存関係

- READMEにはPython 3.10以上が必要とあり、pipでインストール可能と記載されています。その他の依存関係はREADMEだけでは確認できません。

## 実行条件

- README記載では、Python 3.10以上が必要です。実機利用のセットアップ手順は公式ドキュメントのSetupページを参照するよう案内されています。MacOSではMuJoCoの可視化に`mjpython`を使う例があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 複数技能の移動システムを試す場合、READMEでは次の流れを案内しています。1) Keyframe Appで参照動作を作成。2) `python toddlerbot/locomotion/train_mjx.py --gin-file <skill_name> --env <skill_name>`で技能ごとのRLポリシーを訓練。3) `python toddlerbot/skill_classifier/data/collect_real_world_skill_data.py`でステレオRGBフレームを収集し、`python toddlerbot/skill_classifier/data/create_depth_data.py`で深度データを作成、`python toddlerbot/skill_classifier/training/train.py <data_dir>`で分類器を訓練。4) `python toddlerbot/skill_classifier/run_foundation_stereo.py`で深度推定サーバーを起動し、`run_multiple_policy.py`内の`POLICY_CONFIGS`に訓練済みポリシーのチェックポイントを設定してから、`python toddlerbot/policies/run_multiple_policy.py --skill-classifier <classifier_checkpoint>`を実行します。READMEはチェックポイントの配布先としてGoogle Driveも案内しています。実機での再現性は独立に確認していません。

## 変更履歴

- 2026-12-22: 初回登録
