---
name: "AutoSim"
genre: "coding-agent"
url: "https://github.com/SakanaAI/AutoSim"
repo: "SakanaAI/AutoSim"
license: "Apache-2.0"
stars: 174
language: "TypeScript"
created: "2026-11-25"
updated: "2026-12-22"
forks: 23
open_issues: 0
commits_30d: 39
commit_cadence: "daily"
commits_90d: 39
size_kb: 35976
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/SakanaAILabs/status/2130799656636391562"]
fetched_at: "2026-12-28T08:17:06.088264+00:00"
---

# AutoSim

## 出来ること

- 観測データや軌跡データと問いを与えると、コーディングエージェントが予測プログラムを作成し、AutoSimの評価結果を見ながら改良できます。READMEでは、方程式、境界条件、数値手法、推定パラメータをまとめて探索できると説明されています。プログラム、予測、スコア、各版の分析はローカルのSQLiteナレッジベースに保存されます。結果ビューアではロールアウト、残差、指標、コードを確認でき、対応する場合は数式とコードの対応も表示できます。

## 目的・背景

- READMEはこの方法を「programmatic regression」と呼び、物理系の観測データから読み取り・実行・編集できるシミュレータを作る用途を説明しています。READMEの記述によると、論文では20の物理データセット上で8手法を比較し、最終予測時点の誤差中央値が同率を含めて9データセットで最小でした。これはREADMEが紹介する論文結果であり、独立した再測定ではありません。

## 依存関係

- CLIはnpmからインストールします。評価環境の作成にはuvまたはPythonを使います。検索には認証済みのコーディングエージェントが必要です。

## 実行条件

- README記載の条件はmacOSまたはLinux、Git、Node.js 22.13以降（npmを含む）、uvまたはPython 3.10–3.14です。Linuxではbubblewrap（bwrap）も必要です。評価器のローカル確認はモデルアカウントなしで実行できます。新しいプログラムの探索には認証済みコーディングエージェントが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `npm install -g @sakana-ai/autosim` を実行します。
2. `autosim setup` と `autosim doctor` で評価用Python環境を準備・確認します。
3. `autosim example copy first-run --stage` で例を作り、`cd first-run` の後、`autosim evaluate --app autosim --datasets damped_wave --program autosim/tools/reference_damped_wave.py` を実行して評価器を確認します。
4. 認証済みエージェントで検索する場合は、データに適した環境を選んでから `autosim doctor --agent claude`、続けて `autosim run --app autosim --datasets damped_wave --agent claude --iterations 2 --kb ../runs/first/kb.sqlite` を実行します。最後に `autosim viz ui ../runs/first` で結果を閲覧します。

## 変更履歴

- 2026-12-28: 初回登録
