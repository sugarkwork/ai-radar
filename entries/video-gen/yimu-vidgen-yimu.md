---
name: "YiMu v1"
genre: "video-gen"
url: "https://github.com/YiMu-VidGen/YiMu"
repo: "YiMu-VidGen/YiMu"
license: "Apache-2.0"
stars: 100
language: "Python"
created: "2026-12-18"
updated: "2026-12-30"
forks: 2
open_issues: 1
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 28294
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「専用LoRAは4.15GB」「公式リアルタイム生成は8-way並列処理とFP8で実績」という記述は、添付READMEでは確認できません。家庭用GPU 1枚での動作も未確認です。READMEはローカル実行例と60秒動画の生成例を記載しています。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/mapte_fireball/status/2138186689289892131"]
fetched_at: "2026-12-30T15:54:28.311445+00:00"
---

# YiMu v1

## 出来ること

- 参照画像、音声参照、テキスト指示から、同期した音声と動画を生成するモデル群です。READMEでは、声の特徴の選択、発話や身体動作の指示、物体との相互作用、生成中のシーン編集を説明しています。付属例では60秒動画を生成します。

## 目的・背景

- YiMu v1は、リアルタイムの音声・映像アバター生成を目的とするシリーズ初のモデルとして紹介されています。

## 依存関係

- READMEの手順はPython 3.12、CUDA 12.6対応のNVIDIAドライバー、PyTorch 2.12.0とtorchvision 0.27.0を指定し、requirements.txtをインストールします。チェックポイントはMiniMax-H3、Pika H3 Flex、YiMu v1の3種を案内し、約140 GiBの容量を見込むよう記載しています。

## 実行条件

- README記載の環境はLinux、Python 3.12、CUDA 12.6対応NVIDIAドライバーです。付属例は `bash run.sh example/ref.json showcase.mp4 --seed 42` で実行し、APIキー不要と説明されています。家庭用GPU 1枚での動作条件は記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Exampleに従い、リポジトリを取得して依存関係と3種のチェックポイントを配置した後、`bash run.sh example/ref.json showcase.mp4 --seed 42` を実行します。独自入力では参照画像と音声サンプルを用意し、ショットプランから `generate_prompt.py` でプロンプトを作成して `bash run.sh my_video output.mp4` を実行します。

## 変更履歴

- 2026-12-30: 初回登録
