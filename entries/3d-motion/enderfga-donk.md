---
name: "DONK: Multiplayer World Models with Generative World State"
genre: "3d-motion"
url: "https://github.com/Enderfga/DONK"
repo: "Enderfga/DONK"
license: "Apache-2.0"
stars: 11
language: "Python"
created: "2026-12-11"
updated: "2026-12-11"
forks: 1
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 15080
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、Quick Startでは1台をキーボード操作し、残りの席にはMIRA公開Rocket Leagueテスト分割の記録試合を再生します。重みの利用条件はREADMEではなくモデルカード参照とされており、ここでは確認できていません。97% directional compliance、26.7 frames per second per view、60秒ロールアウトの評価などはREADMEの報告で、独立実測ではありません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/S1MP23503787/status/2131539616188502133"]
fetched_at: "2026-12-27T15:14:59.168701+00:00"
---

# DONK: Multiplayer World Models with Generative World State

## 出来ること

- READMEの説明では、プレイヤー操作を入力として、マルチプレイヤーゲームの各プレイヤー視点と共有されたボール・車両の状態を一緒に生成します。状態は各ステップで読み取り・編集でき、Rocket Leagueではボール状態への変更を4視点へ反映する例が示されています。Rocket LeagueとCounter-Strike 2を扱うと記載されています。

## 目的・背景

- マルチプレイヤーの複数視点で、ボールや車両の状態を共有するワールドモデルを提供する研究プロジェクトです。READMEは、共有状態の編集、1ステップ生成、長時間ロールアウトを主な特徴として挙げています。記載された性能・評価値はREADME上の報告です。

## 依存関係

- READMEはMIRAのコードと公開Rocket Leagueデータを利用し、codecは固定したDINOv3 encoder上のMIRA representation autoencoderに従うと説明しています。追加の依存関係の詳細はREADME本文に記載されていません。

## 実行条件

- README記載のQuick Startは、リポジトリをcloneして `pixi run setup` を実行し、Hugging Face CLIで重みを `./weights` に取得した後、`python scripts/play.py weights/rocket_league/student_1step --steps 1 --data-dir ./data/rocket_league` を実行します。ブラウザ画面で1台をキーボード操作し、他の席はMIRAの公開Rocket Leagueテスト分割から記録試合を再生すると説明されています。DINOv3とデータセットの準備はinference guide参照とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `git clone https://github.com/Enderfga/DONK && cd DONK`
2. `pixi run setup`
3. `hf download Enderfga/DONK --local-dir ./weights`
4. `python scripts/play.py weights/rocket_league/student_1step --steps 1 --data-dir ./data/rocket_league`

## 変更履歴

- 2026-12-27: 初回登録
