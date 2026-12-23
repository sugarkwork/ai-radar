---
name: "PEAR"
genre: "other"
url: "https://github.com/mit-han-lab/pear"
repo: "mit-han-lab/pear"
license: "Apache-2.0"
stars: 1478
language: "Python"
created: "2026-11-13"
updated: "2026-12-23"
forks: 87
open_issues: 13
commits_30d: 17
commit_cadence: "weekly"
commits_90d: 25
size_kb: 5040
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるLIBEROの成功率、未学習ロボットや指示での成功率、他モデルとの比較は、添付READMEでは確認できないため未確認。READMEはRTX 5090をモデルサーバーの対応ハードウェアとして挙げているが、学習をRTX 5090一台で実行できるとは確認できない。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/neuronxwhite/status/2122962698484785571"]
fetched_at: "2026-12-23T18:49:52.076029+00:00"
---

# PEAR

## 出来ること

- ロボット向け推論モデルをシミュレーション内の強化学習で学習する基盤。READMEでは、LIBEROなどのロボットベンチマーク評価と、YAMまたはSO-101を動かすロボットステーションへのデプロイも案内されています。

## 目的・背景

- PEARは、エージェント型ロボティクス向けのポストトレーニングエンジンとして説明されています。公式READMEによると、公開された27B推論モデルは実演データなしでシミュレーション内学習を行ったとのことです。

## 依存関係

- READMEは、学習にverl、Ray、FSDP、シーケンス並列化などを挙げ、CPU上のMuJoCoとGPU上のIsaac Simを同じRayクラスタで使う構成を説明しています。LIBERO向けの導入スクリプトは、モデル・LIBERO・学習環境をインストールします。

## 実行条件

- README記載の対応ハードウェアは、学習向けにNVIDIA H100・H200、モデルサーバー向けにGB300・RTX PRO 6000・RTX 5090です。投稿にある「RTX 5090一台でデプロイ」はモデルサーバーについてはREADMEと整合しますが、学習を一台で実行できることはREADMEから確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GPUノードで次を実行します。
```bash
git clone https://github.com/mit-han-lab/pear.git && cd pear
export WORK_DIR=<全ノードから参照できるディレクトリ>
bash scripts/install.sh libero_run
```
その後、Rayクラスタを起動して実行します。詳細は公式READMEのInstallation、Quick Start、Recipesを参照してください。

## 変更履歴

- 2026-12-23: 初回登録
