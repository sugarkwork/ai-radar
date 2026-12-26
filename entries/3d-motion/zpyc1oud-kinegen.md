---
name: "KineGen"
genre: "3d-motion"
url: "https://github.com/zpyc1oud/KineGen"
repo: "zpyc1oud/KineGen"
license: "Apache-2.0"
stars: 21
language: "Python"
created: "2026-09-30"
updated: "2026-12-24"
forks: 0
open_issues: 4
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 48683
archived: false
flags: ["unverified"]
risk_notes: "READMEの主な手順はWindows x64／Unreal Engine 5.8を前提とし、UE用C++ビルドツール、Git LFS、uvが必要。GPU学習ではCUDA 12.8ドライバーが任意で必要。安定した歩行は学習完了だけでは保証されず、READMEも書き出し前に録画を確認するよう案内している。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/BeyondTheBoxCN/status/2136696005395681342"]
fetched_at: "2026-12-26T20:21:37.313667+00:00"
---

# KineGen

## 出来ること

- Unreal Engine 5.8 Chaosで二足・四足・六足ロボット向け移動ポリシーを学習し、ONNXとして出力してゲーム内で実行するためのプロジェクト。READMEは、Blueprintで移動入力を渡し、ロボットPawnのDefault Behaviorにインポートしたポリシーを設定する流れを説明している。実行時にPythonは不要とREADMEに記載されている。

## 目的・背景

- Blueprintが目標や移動入力を扱い、KineGenが入力を関節指令へ変換し、Unreal Engine 5.8 Chaosが物理シミュレーションを行う構成。学習用Pythonスタックとゲーム内デプロイの境界はONNXファイルと説明されている。これらはREADMEの説明であり、独立した動作評価ではない。

## 依存関係

- README記載の開発・ビルド要件はWindows x64、Unreal Engine 5.8、同エンジン用C++ビルドツール、Git LFS、uv。GPU学習時はCUDA 12.8ドライバーを追加指定でき、CPU用依存関係も案内されている。

## 実行条件

- READMEはWindows x64向けとしており、Unreal Engine 5.8（synchronous Chaos）を要求する。ゲームへのデプロイはWin64の手順を記載。Blueprintのみの対象プロジェクトでUERLEngine用ゲームバイナリがない場合、パッケージ前にC++ Game Targetを追加するよう説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickStartでは、Git LFSを有効化してリポジトリを取得し、`git lfs pull`、`uv sync --locked --extra cpu`、`uv run kinegen init`、`uv run python scripts/dev.py build editor`を実行する。その後、`engine/UERLHost.uproject`をUnreal Editorで開き、Plugin Content内の`L_UERLQuickStart`を再生する。独自学習は`uv run kinegen check task KineGen-PhantomX-Walk`、`uv run kinegen train ...`、録画確認、`uv run kinegen export ...`の順。

## 変更履歴

- 2026-12-26: 初回登録
