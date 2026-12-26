---
name: "Math-To-Manim"
genre: "video-gen"
url: "https://github.com/HarleyCoops/Math-To-Manim"
flags: ["unverified"]
risk_notes: "動画生成機能や所要時間などはREADMEに記載された作者側の説明。独立した実行確認はしていない。READMEの「verified 3D films」が何を検証済みとするか、記載範囲だけでは確認できない。"
repo: "HarleyCoops/Math-To-Manim"
stars: 3425
forks: 392
open_issues: 2
size_kb: 458546
language: "Python"
created: "2025-01-20"
updated: "2026-12-25"
archived: false
license: "MIT"
commits_30d: 96
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/0xGky/status/2136759423582237002"]
fetched_at: "2026-12-26T10:47:55.948491+00:00"
---

# Math-To-Manim

## 出来ること

- 数学論文、Lean 4の記述、研究上の問いをもとに、ManimとBlender EEVEEを使った3D解説動画を生成するツールとしてREADMEに説明されている。Quickstartでは、論文の要旨・導入部をbriefにして実行し、計画段階、各幕のコード生成、レンダリング、結合を経て動画を作る手順を掲載。

## 目的・背景

- 数学論文や研究内容を映像化するパイプラインを提供し、動画生成に使うオープンなコーディングモデルの訓練にも取り組むとREADMEに記載。これらはリポジトリ作者の説明であり、独立評価ではない。

## 依存関係

- READMEのQuickstartではGit、Python 3.11以上、Node.js 18以上とnpm、ffprobeを含むFFmpeg、dvisvgmを含むLaTeXが必要。MacではCairo、Pango、pkg-configも必要とされる。追加でPythonパッケージを`pip install -e ".[studio]"`で導入し、Claude Codeをnpmでインストールする手順がある。

## 実行条件

- READMEではMacまたはPCで実行し、Claude Fable 5.2を含むClaudeサブスクリプションへのサインインが必要、APIキーは不要と説明。Quickstartの例は`math-to-manim-mythos run --brief-file brief.txt --render -q h --fps 30`。作者の記載では、出力は1080p・最大240秒・8幕で、最近の7〜8幕の動画は70〜90分かかった。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuickstartに従い、リポジトリをcloneし、仮想環境を作成して`python -m pip install -e ".[studio]"`を実行。Claude Codeを導入して`claude auth login`を済ませ、`math-to-manim-mythos doctor --ping`でチェックする。論文の要旨と導入部を含むbriefを用意し、`math-to-manim-mythos run --brief-file brief.txt --render -q h --fps 30`を実行する。

## 変更履歴

- 2026-12-26: 初回登録
