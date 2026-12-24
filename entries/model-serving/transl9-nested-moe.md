---
name: "Nested-MoE"
genre: "model-serving"
url: "https://github.com/Transl9/Nested-MoE"
repo: "Transl9/Nested-MoE"
license: "Apache-2.0"
stars: 47
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 2
open_issues: 1
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 23092
archived: false
flags: ["unverified"]
risk_notes: "性能値はREADME記載の9ベンチマーク平均で、個別ベンチマークの変化や評価条件の詳細はこの資料だけでは確認できない。重み、Expert順序、データセットにはコードと別の利用条件がある。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/rS_alonewolf/status/2135729641415753985"]
fetched_at: "2026-12-24T04:29:25.293663+00:00"
---

# Nested-MoE

## 出来ること

- 事前学習済みMoEモデルを1回の学習で複数のメモリ予算に適応させ、エクスポート時に各層で保持するExpert数を選べる。トークンあたりに有効化するExpert数は維持するとREADMEにある。Qwen3.5-35B-A3Bでは、256個中128個を保持したモデルが、9ベンチマーク平均で元モデルの97.1%を維持したと報告されている。

## 目的・背景

- 異なるVRAM容量に合わせたモデルサイズを、個別に再学習せず用意することを目的とする。READMEの説明ではExpertを層ごとに順位付けし、順位の先頭からExpertを選択。学習時に複数サイズを共同で蒸留し、共有重みを更新する。

## 依存関係

- READMEのQuick startではPython 3.11の仮想環境を作成し、`python -m pip install .`でインストールする。推論・Hub・Vision機能は`python -m pip install '.[hub,infer,vision]'`で追加する。詳細な依存関係はREADME内の各手順を参照。

## 実行条件

- READMEの例ではPython 3.11を使用する。Qwen3.5-35B-A3Bの24 GiB重み予算で最大64 Expert、重み容量20.36 GiBの構成を選べると記載。KV cacheとランタイムには追加メモリが必要で、初回の例示エクスポートでは65.41 GiBを順次ダウンロードすると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例は、リポジトリをcloneし、Python 3.11の仮想環境を作成・有効化して`python -m pip install .`を実行後、`nmoe plan --model Qwen3.5-35B-A3B --max-gib 24`でサイズを選ぶ。推論を試す場合は`python -m pip install '.[hub,infer,vision]'`の後、READMEの`nmoe download`および`nmoe run`例を実行する。

## 変更履歴

- 2026-12-24: 初回登録
