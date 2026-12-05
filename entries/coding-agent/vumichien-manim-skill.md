---
name: "manim-skill"
genre: "coding-agent"
url: "https://github.com/vumichien/manim-skill"
repo: "vumichien/manim-skill"
stars: 11
forks: 0
open_issues: 1
size_kb: 1273
language: "Python"
created: "2026-05-07"
updated: "2026-11-02"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/lumenxbt/status/2123898750494019842"]
fetched_at: "2026-11-22T14:27:05.179299+00:00"
---

# manim-skill

> 出典の確認日時: 2026-11-22 14:26 UTC ～ 2026-11-22 14:27 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Claude Codeの4役割のエージェントパイプラインで、トピック、研究論文、数学概念をもとにManim Communityでアニメーションを構成・レンダリングする。出力は動画に加え、ストーリーボード、シーンごとのPythonファイル、ナレーション原稿、summary.md。READMEではライブアクション映像、フレーム単位のモーショングラフィックス編集、3Dモデリング用途を対象外としている。

## 目的・背景

- 教育用解説動画や研究成果の可視化など、動画を一コマずつプログラムする代わりに内容を記述して作成する用途を想定している。

## 依存関係

- Claude Code、Git、Python 3.11以降が必要。セットアップスクリプトはuvを利用し、Manim、pycairo、numpy、音声・資料取り込み関連の依存パッケージを仮想環境に導入する。pycairo用wheelが使えない場合はMSVC Build Toolsが必要になることがあり、数式描画にはMiKTeX、音声ミキシングにはffmpegが関係する。

## 実行条件

- README記載の導入手順はWindows 10/11とPowerShell向け。Claude Codeでプラグインを追加し、プラグインのinstall.ps1で環境を構築する。起動前にプラグインの仮想環境を有効化する。READMEは、未有効化だと実装エージェントがシステムPythonを使い、Manim未導入で失敗しうると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順に従い、Claude Code内で`/plugin marketplace add vumichien/manim-skill`と`/plugin install manim-skill@manim-video-marketplace`を実行。続いてPowerShellからプラグインの`scripts/install.ps1`を実行し、`.venv`を有効化してからClaude Codeを起動する。例: `/manim-skill:manim-video --idea "Why is the sky blue?"`。

## 変更履歴

- 2026-12-05: 初回登録
