---
name: "GameDevBench"
genre: "eval"
url: "https://github.com/waynchi/gamedevbench"
repo: "waynchi/gamedevbench"
stars: 174
forks: 13
open_issues: 5
size_kb: 1215151
language: "Python"
created: "2026-02-10"
updated: "2026-10-19"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 3
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/cutetoxicguy/status/2136477086269558886"]
fetched_at: "2026-12-25T17:00:36.774008+00:00"
---

# GameDevBench

## 出来ること

- Godot上のゲーム開発タスク333件を使い、LLMエージェントのタスク完了能力を評価する。タスクは2Dグラフィックス・アニメーション、3Dグラフィックス・アニメーション、UI、ゲームプレイロジックの4カテゴリ。シーン、スクリプト、シェーダー、スプライト、アニメーションなど複数種類の要素を扱う。

## 目的・背景

- ゲーム開発では、コードベースの操作に加えて、シェーダーやアニメーションなどの素材と画面上の状態を扱う必要がある。GameDevBenchはWebおよび動画チュートリアルをもとにしたタスクで、ゲーム開発エージェントの評価を支援する。視覚フィードバックによる性能変化も評価対象として説明されている。

## 依存関係

- Godot 4.4.1、Python 3.10以上が前提。OpenHandsを使う場合はPython 3.12以上。エージェント実行は既定でstrict confinementとなり、bubblewrap（bwrap）が必要。Linuxで画面を使うタスクにはXvfbとxauthパッケージが必要とREADMEに記載。

## 実行条件

- 公式検証とリーダーボード実行にはGodot 4.4.1が必要で、CLIは既定で他のバージョンを拒否する。新しいGodot版はGODOT_ALLOW_NEWER=1で試せるが、その結果はリーダーボードと比較できない。エージェントとモデルを指定してbenchmark_runner.pyを実行する。MCPスクリーンショット機能はmacOS、またはXvfbとffmpegを備えたLinuxに対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Godot 4.4.1とPythonを用意する。2. `bash unzip_tasks.sh`でタスクを展開する。3. 必要なエージェントを導入して設定する。4. `uv run python gamedevbench/src/benchmark_runner.py --agent AGENT --model MODEL run --task-list tasks.yaml`を実行する。セットアップ確認には`uv run python validate_tasks.py`を使う。

## 変更履歴

- 2026-12-25: 初回登録
