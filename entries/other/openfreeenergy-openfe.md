---
name: "openfe"
genre: "other"
url: "https://github.com/OpenFreeEnergy/openfe"
repo: "OpenFreeEnergy/openfe"
license: "MIT"
stars: 357
language: "Python"
created: "2022-01-24"
updated: "2026-12-18"
forks: 66
open_issues: 475
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 90098
archived: false
flags: ["unverified"]
risk_notes: "READMEには最新リリースの導入方法としてmamba、Docker、単一ファイルインストーラーが挙げられていますが、各方法の詳細な依存関係や実行条件はREADME本文にありません。README記載の開発版手順は未検証です。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/peter_xie3/status/2135022883281801671"]
fetched_at: "2026-12-21T16:23:49.034248+00:00"
---

# openfe

## 出来ること

- アルケミカル自由エネルギー計算の計画と実行を行うPythonパッケージです。READMEでは、分子シミュレーションおよび創薬分野向けのオープンソースツールとして紹介されています。

## 目的・背景

- Open Free Energyは、分子シミュレーション向けの堅牢で寛容なライセンスのオープンソースツールを提供することを目的とするコンソーシアムとして説明されています。

## 依存関係

- 開発版のREADME手順では、依存関係を`environment.yaml`からmambaで導入します。個別の依存パッケージ一覧はREADME本文にありません。

## 実行条件

- Pythonパッケージです。READMEには最新リリースの導入手段としてmamba、Docker、単一ファイルインストーラーが記載されています。必要なOSや個別の実行環境条件はREADME本文から確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式リポジトリの開発版手順：`mamba env create -f environment.yaml`を実行し、`mamba activate openfe`で環境を有効化。その後、リポジトリ内で`python -m pip install --no-deps .`を実行します。

## 変更履歴

- 2026-12-22: 初回登録
