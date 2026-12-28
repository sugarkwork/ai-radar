---
name: "Open Higgsfield"
genre: "image-gen"
url: "https://github.com/synvia-corp/Open-Higgsfield"
repo: "synvia-corp/Open-Higgsfield"
license: "MIT"
language: "JavaScript"
stars: 812
created: "2026-12-04"
updated: "2026-12-24"
forks: 140
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 14768
archived: false
flags: ["unverified"]
risk_notes: "モデル数や各機能の実用性はREADMEの記載に基づき、独立検証していない。利用するクラウドモデルの料金・条件は各プロバイダーに依存する。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/TheArthiAI/status/2130539430536683876"]
fetched_at: "2026-12-28T18:51:59.934822+00:00"
---

# Open Higgsfield

## 出来ること

- READMEによると、画像生成・参照画像を使った編集・アップスケール、動画生成・編集・延長・モーション制御・リミックス・リップシンク等、音声合成・音声クローン・ボイスチェンジャー・音楽生成を扱う。AI Agentや各種制作スタジオ、ワークフローも含むと説明されている。クラウドAPIまたはローカルGPUでの生成に対応するとしている。

## 目的・背景

- READMEは、画像・動画・音声を一つのアプリから扱う、Higgsfieldのオープンソース代替として紹介している。アプリ自身はコンテンツフィルターを追加しないと説明し、生成結果はモデルとホスト側に依存すると記載している。

## 依存関係

- ソースからの起動手順ではPython 3.9以上とrequirements.txtの依存パッケージを使用。クラウド生成にはVideoRouter、OpenRouterまたはVercel AI GatewayのAPIキーが必要。Faceless Studioとペットのリップシンク楽曲にはffmpegが必要。ローカルGPU生成はstable-diffusion.cppまたはWan2GP経由と記載されている。

## 実行条件

- README記載のデスクトップ配布対象はmacOS（Apple silicon、M1以降）、Windows x64、Linux x64。ソースからのQuick startはPython 3.9以上。ローカルGPUモデルのワンクリックエンジンはApple silicon搭載MacとWindowsで利用でき、Linuxでは自分でビルドすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick start: `git clone https://github.com/synvia-corp/Open-Higgsfield.git`、`cd Open-Higgsfield`、`python3 -m venv .venv && source .venv/bin/activate`、`pip install -r requirements.txt`、`python app.py`。初回のクラウド生成時に設定画面でAPIキーを指定する。

## 変更履歴

- 2026-12-28: 初回登録
