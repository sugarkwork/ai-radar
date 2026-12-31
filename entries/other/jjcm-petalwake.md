---
name: "Petalwake"
genre: "other"
url: "https://github.com/jjcm/petalwake"
repo: "jjcm/petalwake"
license: "MIT"
stars: 217
language: "Python"
created: "2026-11-10"
updated: "2026-11-12"
forks: 48
open_issues: 3
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 5
size_kb: 135905
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/BeyondTheBoxCN/status/2138485298346487891"]
fetched_at: "2026-12-31T09:16:56.019531+00:00"
---

# Petalwake

## 出来ること

- 花畑や海岸、町並みを低空飛行するブラウザーゲーム。READMEでは、Blenderを使って町の建物を作る工程も説明している。建物ごとのPythonスクリプトで小規模な部品キットを使い、道路に沿った配置、地形の調整、LOD付きチャンクへの梱包などを行う構成。

## 目的・背景

- ほうきの後流をシミュレーションし、花びら、草、海面の飛沫などに影響させるゲームとして説明されている。

## 依存関係

- READMEによると、ゲーム本体はthree.js r187を使うバニラJavaScriptで、WebGL2とカスタムシェーダーを使用。ローカル実行の地形ベイクにはPythonスクリプトがあり、建物モデルもBlender上でPythonスクリプトから作成すると説明されている。個々のPython依存パッケージは、提供されたREADME本文では確認できない。

## 実行条件

- README記載ではデスクトップブラウザーとWebGL2が必要。ローカル起動は `python3 tools/serve.py` でHTTP配信し、開発・確認環境はChromeのみ。初回ロードは約95 MBと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリを取得し、`python3 tools/serve.py` を実行して、表示されたHTTP URLをデスクトップのWebGL2対応ブラウザーで開く。Blenderによる町並み制作の詳細は `tools/town/README.md` を参照する。

## 変更履歴

- 2026-12-31: 初回登録
