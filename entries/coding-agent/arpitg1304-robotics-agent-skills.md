---
name: "Robotics Agent Skills"
genre: "coding-agent"
url: "https://github.com/arpitg1304/robotics-agent-skills"
repo: "arpitg1304/robotics-agent-skills"
license: "Apache-2.0"
language: "Python"
stars: 481
forks: 66
open_issues: 3
size_kb: 20984
created: "2026-02-26"
updated: "2026-12-17"
archived: false
commits_30d: 32
commits_90d: 39
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/LuoH45ub/status/2134567486204821929"]
fetched_at: "2026-12-21T04:23:31.397577+00:00"
---

# Robotics Agent Skills

## 出来ること

- READMEによると、Claude CodeプラグインまたはSKILL.mdを読めるエージェント向けに、ROS 1/ROS 2、認識、テスト、デプロイ、セキュリティ、ロボット学習、シミュレーションなどのロボティクス知識スキルを提供する。実験的な「Code as policy」では、エージェントが名前付きの確認ステップを含むPythonポリシーを書き、MuJoCoまたはARMATUREシミュレーターで実行し、記録を見て修正する流れを説明している。これらはREADMEに記載された機能説明。

## 目的・背景

- ロボットの動作をエージェントが書いたプログラムとして作成し、シミュレーションで試して記録を基に修正する方法を示す。READMEは、コード作成後のポリシー実行ではモデルがループ内に入らないと説明している。READMEに記載された単発の実行例は、スキルが性能を向上させる測定結果ではないと明記されている。

## 依存関係

- 基本手順はPython 3.10以上とGitを前提に、リポジトリをクローンして仮想環境を作り、`robot-env-protocol`と`harness`をインストールする。README記載のArmature手順にはNode.js 22以上が必要で、Pandaをカメラで動かすライブ手順にはChromeも必要。ワークフローにより追加条件が異なる。

## 実行条件

- READMEの基本セットアップはBashまたはzshでの実行例。MuJoCo例ではセットアップ後に`rah run`と`rah verify`を実行する。Armatureのヘッドレス例はNode.js 22以上でビルドしたArmatureを使い、`rah author run`を実行する。カメラを使うライブ例はNode.js 22以上とChromeを前提とする。READMEの手順に基づく記載であり、この環境での実行確認はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Python 3.10以上とGitを用意し、README記載のBash/zshコマンドでクローン、仮想環境作成、有効化、`pip install ./robot-env-protocol ./harness`を行う。MuJoCoのカメラポリシー例は`rah setup mujoco`の後、`rah run harness/examples/camera_stack/policy.py --rig mujoco-panda-cameras --task stack-blocks --seeds 1 --keyframes`で実行し、`rah verify`で検証する。コマンドは公式README記載の手順。

## 変更履歴

- 2026-12-21: 初回登録
