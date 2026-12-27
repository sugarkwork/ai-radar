---
name: "PixelAI-Tools"
genre: "other"
url: "https://github.com/Tolgrim-arch/PixelAI-Tools"
repo: "Tolgrim-arch/PixelAI-Tools"
license: "MIT"
stars: 12
language: "Python"
created: "2026-11-14"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 45022
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・出力例は独立した動作確認ではない。投稿にあるヨットの24フレーム、16方向シートなどの具体的な構成はREADMEでは確認できず、再現性・実用性は未確認。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/cutetoxicguy/status/2132105764147736821"]
fetched_at: "2026-12-26T23:50:52.017601+00:00"
---

# PixelAI-Tools

## 出来ること

- JSONレシピとCLIコマンドから、スプライト、スプライトシート、アニメーション、アイソメトリック建築、ボクセルスプライトスタック、手続き型VFXなどを作成・出力するPythonツールキット。READMEは`pixelai stack ortho`、`carve`、`bake`を使うスタックの流れと、複数方向シートの作例を掲載している。

## 目的・背景

- ゲーム開発向けに、生成物を再現可能なコマンドとJSONレシピで作り、同じツールチェーンからPNGシート、GIF、メタデータ、プレビューを出力することを目的としている。AIコーディングエージェント向けに、コマンドをJSON形式で調べられる機能もREADMEに記載。

## 依存関係

- READMEのQuickstartはPython 3.11以上と、リポジトリをcloneした後の`python -m pip install -e .`を案内している。個別の依存パッケージ一覧はこのREADME本文では確認できない。

## 実行条件

- Python 3.11以上。CLIのインストール・起動例として`python -m pip install -e .`、`pixelai --help`を記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- `git clone https://github.com/Tolgrim-arch/PixelAI-Tools.git`で取得し、リポジトリ内で`python -m pip install -e .`を実行。例として`pixelai vfx gem -o gem.gif --frames 16 --scale 4`でGIFを出力する。

## 変更履歴

- 2026-12-27: 初回登録
