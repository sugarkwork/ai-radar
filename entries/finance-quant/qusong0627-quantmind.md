---
name: "QuantMind"
genre: "finance-quant"
url: "https://github.com/qusong0627/QuantMind"
repo: "qusong0627/QuantMind"
license: "AGPL-3.0"
stars: 2144
language: "Python"
created: "2026-04-15"
updated: "2026-12-25"
forks: 492
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 283584
archived: false
flags: ["unverified"]
risk_notes: "機能・市場対応はREADME上の説明で、独立した動作確認や性能評価条件は確認していない。バックテストや模擬取引の説明から実取引の成果を推定できない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/_zheergen/status/2124668901627998508"]
fetched_at: "2026-12-27T06:27:37.034163+00:00"
---

# QuantMind

## 出来ること

- 公式READMEは、Qlibを使ったイベント駆動バックテスト、モデル訓練と一括推論、因子探索、選股、ローカルT+1模擬取引を説明している。QuantBotから自然言語で操作でき、微信・QQ・飛書などのIM連携も記載されている。これらはREADMEに記載された機能で、独立した動作確認や性能評価を示すものではない。実取引の成果を示す情報としては扱えない。

## 目的・背景

- READMEでは、QlibとRD-Agentを統合し、データ準備から因子探索、学習、推論、バックテスト、模擬取引、監視までをまとめる量的分析プラットフォームとして紹介されている。

## 依存関係

- READMEの記載では、Qlib、RD-Agent、Dockerを利用し、Python 3.10以上とTypeScript 5.xを使用する。データ準備にはQuantDB APIキーによる同期、またはModelScopeのデータセットを使う方法が案内されている。

## 実行条件

- READMEはDockerでの構成を案内し、Ubuntu 22.04または24.04を推奨している。オンラインの一括デプロイ手順はシェルスクリプトをCDNから取得して実行する形式。ここではコマンドを紹介するにとどめ、実行はしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのオンライン一括デプロイ例は、サーバー上で `curl -fsSL https://quantmindai.cn/gitea/qusong0627/QuantMInd/raw/branch/master/deploy/full-deploy.sh | sudo bash` を実行する手順。起動後のWebコンソールは `http://<サーバー IP>:3000`、APIは `http://<サーバー IP>:8000` と記載されている。

## 変更履歴

- 2026-12-27: 初回登録
