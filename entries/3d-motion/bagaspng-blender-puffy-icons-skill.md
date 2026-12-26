---
name: "Blender Puffy Icons"
genre: "3d-motion"
url: "https://github.com/bagaspng/blender-puffy-icons-skill"
repo: "bagaspng/blender-puffy-icons-skill"
license: "MIT"
stars: 38
language: "Python"
created: "2026-12-21"
updated: "2026-12-21"
forks: 3
open_issues: 0
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 10
size_kb: 11304
archived: false
flags: ["unverified"]
risk_notes: "README記載のレンダリング時間（RTX 2050で約3.5〜4分/アイコン）や、出力品質・QCの実用性は独立確認していない。手元環境での再現性も未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/dextune/status/2136718659708158099"]
fetched_at: "2026-12-26T23:00:56.012445+00:00"
---

# Blender Puffy Icons

## 出来ること

- READMEによると、宣言的なspec.jsonからBlenderで手続き型のソフトクレイ形状とアニメーションを生成し、FFmpegで透過ProRes 4444動画を書き出すリポジトリ。プレビュー、モーション確認、最終書き出しの各コマンドと、アルファの縁やループ継ぎ目などを調べるQC機能が記載されている。

## 目的・背景

- アイコンごとに壊れやすいbpyスクリプトを一から書く代わりに、短いJSON仕様から形状・照明・アニメーション・出力を構成するワークフローとして説明されている。

## 依存関係

- README記載の前提ツールはBlender 5.1以降、FFmpeg（prores_ksエンコーダーを含む）、Python 3.10以降。ffmpegとffprobeをPATHに通し、pip install -r requirements.txtで依存関係を導入する手順が示されている。

## 実行条件

- READMEはWindows、macOS、Linuxでの実行を案内し、Blenderの標準起動（factory startup）でアドオン不要と説明している。環境確認はpipeline.py doctor、出力はpreview、motion、finalの各サブコマンドで行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneしてrequirements.txtをインストールし、pipeline.py doctorで環境を確認する。続けて例として示されたアイコンディレクトリに対しpreview、motion、finalを順に実行する。READMEでは最終出力先をexports/<id>_4k_alpha.movとしている。

## 変更履歴

- 2026-12-26: 初回登録
