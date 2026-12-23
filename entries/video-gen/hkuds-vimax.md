---
name: "ViMax"
genre: "video-gen"
url: "https://github.com/HKUDS/ViMax"
repo: "HKUDS/ViMax"
stars: 13547
forks: 2068
open_issues: 59
size_kb: 189164
language: "Python"
created: "2025-03-30"
updated: "2026-12-23"
archived: false
license: "MIT"
commits_30d: 65
commits_90d: 66
commit_cadence: "daily"
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/369Serena/status/2133889287817236894"]
fetched_at: "2026-12-23T12:08:31.007355+00:00"
---

# ViMax

## 出来ること

- READMEによると、アイデア・脚本・小説から複数ショットの動画を生成する。絵コンテやキーフレームを計画し、ショットを並列レンダリングして結合する。Web UIでは成果物の確認やレンダリング状況の追跡が可能とされる。

## 目的・背景

- 複数ショットの制作で、人物や場所の一貫性を保ちながら制作工程を管理することを目的とする。Code to Videoではコードを使ってローカルで映像を描画し、動画生成モデルを不要とする方式も説明されている。

## 依存関係

- 導入にはuvとPython 3.12以上を使用する。モデル設定はconfigs/agent.local.yamlで行う。ターミナルまたはブラウザー用インターフェースにはNode.js 18以上が必要とREADMEに記載されている。

## 実行条件

- READMEのクイックスタート対象はLinuxとWindows。モデルのAPIキーはVIMAX_LLM_API_KEY、VIMAX_IMAGE_API_KEY、VIMAX_VIDEO_API_KEYでも設定できる。実際の生成条件は選択するモデルに依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- uvを用意し、`uv tool install vimax` を実行する。`mkdir my-vimax-project`、`cd my-vimax-project`、`vimax init` の順に実行する。READMEからリンクされたモデル設定ガイドに従ってconfigs/agent.local.yamlを設定し、プロジェクトディレクトリで `vimax agent` を実行する。

## 変更履歴

- 2026-12-23: 初回登録
