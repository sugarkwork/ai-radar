---
name: "Polybot"
genre: "finance-quant"
url: "https://github.com/ent0n29/polybot"
repo: "ent0n29/polybot"
license: "MIT"
stars: 1114
language: "Java"
created: "2025-12-13"
updated: "2026-02-20"
forks: 193
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 1538
archived: false
flags: ["unverified"]
risk_notes: "READMEは教育・研究目的とし、予測市場取引には金融リスクがあるとしている。README記載の機能・手順は独立した実機検証を行っていない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/KLin3s/status/2132878098903306606"]
fetched_at: "2026-12-26T09:14:21.728224+00:00"
---

# Polybot

## 出来ること

- 公式READMEによると、PolybotはPolymarket向けの複数サービスからなる基盤で、紙上・ライブ取引の実行、戦略実行とマーケットメイク、市場・ユーザー取引データの収集、定量分析と戦略複製スコアリングを提供すると説明されている。ClickHouseとRedpandaによるイベント処理、Grafana・Prometheus等の監視構成、スナップショット分析やバックテスト等の研究ツールも記載されている。READMEにはUp/Down二値市場向け完全セット裁定戦略が含まれるとの説明がある。これらはREADME上の説明で、独立した実機検証結果ではない。

## 目的・背景

- READMEはPolybotをPolymarketの取引実行・市場データ基盤および戦略リバースエンジニアリング用ツールキットと位置付け、教育・研究目的としている。取引には金融リスクがあるため、ライブ資金の利用前に紙上取引で検証するよう記載されている。

## 依存関係

- README記載の前提・構成は、Java 21以上（Amazon Corretto 21推奨）、Maven 3.8以上、Docker Engine/DesktopとComposeプラグイン、研究用スクリプトのPython 3.11以上。基盤にはClickHouse、Redpanda、Grafana、Prometheus、Alertmanagerが含まれる。

## 実行条件

- READMEの推奨手順は、リポジトリをcloneし、必要に応じて.env.exampleを.envへコピーして環境変数をシェルへexportし、./start-all-services.shを実行する流れ。スクリプトは不足する成果物をビルドし、インフラ構成を起動してからdevelopプロファイルですべてのサービスを開始すると説明されている。Spring Bootは.envを自動読込しないため、必要な変数はシェルでexportする。developプロファイルの既定は紙上取引（hft.mode: PAPER）。ライブ取引には秘密鍵やAPI認証情報などの設定項目が示されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Java 21以上、Maven 3.8以上、DockerとComposeプラグインを用意し、README記載のclone手順で取得する。必要なら.env.exampleを.envにコピーし、利用する環境変数をシェルへexportする。次に./start-all-services.shを実行する。停止は./stop-all-services.sh。READMEは起動確認用のcurl例も示すが、URLの一部は取得資料で省略されている。

## 変更履歴

- 2026-12-26: 初回登録
