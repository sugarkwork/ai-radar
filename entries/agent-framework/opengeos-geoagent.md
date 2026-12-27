---
name: "GeoAgent"
genre: "agent-framework"
url: "https://github.com/opengeos/GeoAgent"
repo: "opengeos/GeoAgent"
license: "MIT"
stars: 591
language: "Python"
created: "2026-02-01"
updated: "2026-12-21"
forks: 110
open_issues: 1
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 20
size_kb: 1091
archived: false
flags: ["unverified"]
risk_notes: "README本文が入力内で途中までのため、依存関係・実行条件・最短手順の後半は確認できず、記載を限定した。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2124910850964423157"]
fetched_at: "2026-12-27T15:27:38.228448+00:00"
---

# GeoAgent

## 出来ること

- 地理空間Pythonパッケージ、ライブマップウィジェット、QGISプラグイン向けに、LLMへ構造化ツールを公開する共通エージェント層を提供する。READMEでは、leafmap・anymap・geoai・geemap・STAC・NASA Earthdataなどとの統合、QGISセッションや地図へのバインド、対応プロバイダー設定、削除・保存・高コスト処理前の確認フックを説明している。画像やスクリーンショットを使うプラグインワークフローは、選択したプロバイダーがvisionに対応する場合に利用できると記載されている。

## 目的・背景

- 地理空間ライブラリごとにエージェント機能を個別実装・保守する負担を減らし、共通のインターフェースと統合点を提供することが目的。

## 依存関係

- READMEの確認できた範囲では、コア依存は主にstrands-agentsとpydantic。地理空間パッケージやプロバイダークライアントは任意extraとして説明されている。

## 実行条件

- Pythonパッケージとしてpipで導入する手順が記載されている。QGIS利用時は、GeoAgentをQGISが使うPython環境に導入し、QGIS本体はデスクトップアプリまたはシステムのパッケージ管理で用意するとREADMEにある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- コアのみなら `pip install GeoAgent`。例としてleafmapとOpenAI連携では `pip install "GeoAgent[leafmap,openai]"` が示されている。QGISではQGISが使うPython環境にインストールする。

## 変更履歴

- 2026-12-27: 初回登録
