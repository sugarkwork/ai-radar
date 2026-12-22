---
name: "Real2Sim-Anything"
genre: "3d-motion"
url: "https://github.com/ucwxb/Real2Sim-Anything"
repo: "ucwxb/Real2Sim-Anything"
license: "Apache-2.0"
stars: 466
language: "Python"
created: "2026-12-10"
updated: "2026-12-15"
forks: 1
open_issues: 0
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 17
size_kb: 127716
archived: false
flags: ["unverified"]
risk_notes: "モデルAPIの料金、無料枠、利用上限はREADMEに記載がありません。モデルAPIを使う場合のプロバイダー固有の条件も未確認です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Ryrenz/status/2134953298016735428"]
fetched_at: "2026-12-21T21:52:19.582063+00:00"
---

# Real2Sim-Anything

## 出来ること

- READMEによると、操作動画から編集可能なOpenUSDアセットを生成し、Newtonで録画に合うようシーン物理を調整して、採点付きのHarborタスクとして出力できます。シーン生成・レビュー・ポリシーロールアウトには別々のビジョンモデルを割り当てられます。

## 目的・背景

- 操作動画をシミュレーション可能なシーンやロボットタスクにつなげ、記録済み操作の再生やモデルAPI・Oracle操作によるロールアウトを行うためのプロジェクトとしてREADMEで説明されています。効果や精度の独立評価は確認していません。

## 依存関係

- README記載のQuickstartではLinux、Python 3.12、FFmpegを使用し、`pip install -e '.[steel]'`で導入します。デフォルトのDROIDデモはNewton SteelとRTXを使い、GPU runtimeが必要です。SensorCameraを使うローカルSteel実行では`--device cpu`を指定できます。CUDA 12環境では対応するWarp wheelが必要とされています。

## 実行条件

- DROIDデモはAPIキーなしでローカル実行できるとREADMEにあります。モデルAPIを利用する場合は、プロバイダ設定TOMLを用意し、`key_env`で指定された環境変数にキーを設定して`R2S_API_CONFIG`で設定ファイルを指定します。API料金やプロバイダーごとの利用条件はREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: `git clone https://github.com/ucwxb/Real2Sim-Anything.git`、`cd Real2Sim-Anything`、`python3.12 -m venv .venv`、`source .venv/bin/activate`、`pip install -e '.[steel]'`、`export PXR_WORK_THREAD_LIMIT=1`を実行し、`python examples/droid/run.py microwave --out runs/microwave`または`python examples/droid/run.py bottle --out runs/bottle`でデモを起動します。出力動画や評価記録は`runs/`以下に保存されるとREADMEに記載されています。

## 変更履歴

- 2026-12-22: 初回登録
