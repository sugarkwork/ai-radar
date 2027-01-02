---
name: "OrbisEngine"
genre: "3d-motion"
url: "https://github.com/dtpu/OrbisEngine"
repo: "dtpu/OrbisEngine"
flags: ["unverified"]
risk_notes: "シーン生成や人物再構築の品質、デモの機能はREADMEでの作者説明であり、独立した実機検証は未確認。READMEは途中で切れており、記載範囲を超える条件は不明。"
stars: 8
forks: 1
open_issues: 3
size_kb: 6275
language: "Python"
created: "2026-09-18"
updated: "2026-11-26"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 100
commit_cadence: "monthly"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2138923186624549324"]
fetched_at: "2027-01-02T08:37:02.825890+00:00"
---

# OrbisEngine

## 出来ること

- 公式READMEは、動画から部屋の3D環境と、録画に同期して動く人物・物体を含む4Dシーンを作るプロジェクトと説明している。ブラウザではWASDで移動でき、QuestではWebXRで利用する手順が示されている。READMEには人物との会話やボトルを持つデモの説明もあるが、これらは作者の記述で独立検証済みではない。

## 目的・背景

- 録画カメラの視点に限らず、再構成した空間を移動しながら録画中の出来事を見ることを目指す。READMEの説明では、映像だけでは撮影されていない方向を復元しにくいため、部屋全体を生成してから実映像で補正する方法を採用している。

## 依存関係

- READMEの構成表では、カメラ姿勢・深度推定にPi3X、人物除去と穴埋めにMask R-CNNとLaMa、部屋生成にMarbleとOpenAI vision、任意の補正にgsplat、人物再構築にLHM、ビューアにThree.js・Spark・WebXRを挙げている。GPU処理はModal上で実行し、シーンはS3に保存すると記載。

## 実行条件

- 完全なローカルアプリはBun、Node.js 24以上、uv、FFmpegを要求。ビューアのみはBun 1.2.21以上とChromeを要求。独自動画の処理はuv、Python 3.11または3.12、FFmpegに加え、Modal・World Labs・OpenAIのキーを要求するとREADMEにある。Quest手順にはDeveloper ModeとADB reverseが含まれる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ビューアのみ: `git clone --single-branch --branch main https://github.com/dtpu/OrbisEngine.git`、`cd OrbisEngine`、`bun install --frozen-lockfile`、`bun run demo`。独自動画の処理: 依存関係を用意し、`.env.author`に必要なキーを設定したうえで、README記載の`uv sync --locked --group inference`と`uv run --locked --group inference scripts/run_clip.py ...`を実行する。処理は一度停止してcleaned framesを確認し、続行時に`--gate-pass`を付けると説明されている。

## 変更履歴

- 2027-01-02: 初回登録
