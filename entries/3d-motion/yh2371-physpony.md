---
name: "PhysPony"
genre: "3d-motion"
url: "https://github.com/yh2371/PhysPony"
flags: ["unverified"]
risk_notes: "本体のライセンスは不明。READMEの論文リンクは未設定。 GitHub APIでライセンスを確認できていません。"
repo: "yh2371/PhysPony"
stars: 1
forks: 0
open_issues: 1
size_kb: 1130
language: "Python"
created: "2026-09-03"
updated: "2026-11-02"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/cutetoxicguy/status/2133978096680493102"]
fetched_at: "2026-12-23T09:39:32.490466+00:00"
---

# PhysPony

## 出来ること

- 単眼動画から馬の大域軌道と関節姿勢を推定し、物理シミュレーションで動作を調整する。READMEによれば、軌道にはFastVGGTとUniDepthV2、姿勢推定にはDessieから蒸留したTransformer、物理調整には事前学習済み追跡ポリシーを使用する。

## 目的・背景

- 各フレームの姿勢推定に加え、シーン全体で整合する軌道と物理的に妥当な動作の復元を目指す。READMEではシーケンスごとにシミュレーション内で追跡ポリシーを微調整すると説明している。

## 依存関係

- Conda、Isaac Gym Preview 4、FastVGGT、UniDepthV2、Dessie、hSMALのモデルファイルとUVマップが必要。PhysPonyのkinematic.pthとtracking_policy.ptも指定位置に配置する。UniDepthV2の重みは自動取得される。

## 実行条件

- 軌道・姿勢推定用と物理シミュレーション用のConda環境を分ける。後者はIsaac GymのためPython 3.8を使用。READMEによれば物理調整はL40 1台で1シーケンス約7時間。OSの明示はない。入力はRGB画像、マスク、ボックスのファイル群。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README指定の2つのConda環境を作成し、physpony-simにIsaac Gym Preview 4を導入する。
2. READMEの配置表に従って重みとhSMAL・UVマップを配置する。
3. 動画ごとにフォルダを作り、各フレームを `{frame}_rgb.jpg`、`{frame}_mask.png`、`{frame}_box.txt` として用意する。
4. `conda activate physpony` 後、`bash scripts/run_trajectory.sh data/videos` と `bash scripts/run_kinematics.sh data/videos` を順に実行する。
5. `conda activate physpony-sim` 後、`bash scripts/run_physics.sh data/videos` を実行する。出力は `outputs/physics/<seq>_states.npz`。微調整なしの実行には `ZERO_SHOT=1` を指定する。

## 変更履歴

- 2026-12-23: 初回登録
