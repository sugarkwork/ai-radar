---
name: "Greenware"
genre: "3d-motion"
url: "https://github.com/instruktlabs/greenware"
repo: "instruktlabs/greenware"
license: "Apache-2.0"
stars: 38
language: "Python"
created: "2026-12-15"
updated: "2026-12-26"
forks: 8
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 29429
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、macOSのエディタ取り込みとLinux上のUnrealは未検証、Intel Macも未検証とされている。投稿の「配置後にゲーム内で改訂を保存・再オープンできる」という説明はREADMEの機能説明と整合するが、対応インポーターごとの保持可能な編集内容は異なる。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2133064583019647228"]
fetched_at: "2026-12-26T04:43:19.019009+00:00"
---

# Greenware

## 出来ること

- Pythonプログラムから3Dゲーム素材を作り、形状のプレビューや検査を行ってGLBを出力できる。READMEには、モデル幅の変更に支持部・アタッチメント位置・コリジョンを連動させる例、配置済み素材の改訂を試してプロジェクトに保存・再オープンする機能が記載されている。

## 目的・背景

- 3D素材のソースをGitで管理し、変更を差分でレビューしながら、ゲームに必要なモデルと関連データをまとめて出力する用途。

## 依存関係

- チェックアウトからの導入ではuv、Node.jsとnpmを使用する。README記載のコマンドは`uv sync --locked --python 3.13 --all-extras --all-groups`および`npm ci --ignore-scripts`。通常の導入手順はPython 3.11以降の仮想環境で`python -m pip install greenware`。

## 実行条件

- Windows、macOS、Linuxに対応。x86-64 Windowsおよび互換性のあるx86-64 Linux向けネイティブwheelを提供し、Macではportable wheelを使用する。画像生成には動作するWebGPUグラフィックスドライバーが必要。READMEではmacOSのエディタ取り込み、LinuxのUnreal、Intel Macを未検証としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 仮想環境を作成して有効化し、`python -m pip install greenware`、続けて`greenware discover --capabilities`を実行する。例としてREADMEのベンチ手順では、`greenware examples --query bench`、`greenware examples --copy example:trailstop/bench --out programs`、`greenware build --program programs/trailstop/bench.gw.py --out out`、`greenware measure --bundle out/bench --contacts`、`greenware check --bundle out/bench`の順に実行する。幅などを変えたビルドは`--params`で作成し、`greenware check --against`で既存バンドルと比較できる。

## 変更履歴

- 2026-12-26: 初回登録
