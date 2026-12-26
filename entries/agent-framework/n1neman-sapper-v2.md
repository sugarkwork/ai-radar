---
name: "sapper-v2"
genre: "agent-framework"
url: "https://github.com/N1nEmAn/sapper-v2"
repo: "N1nEmAn/sapper-v2"
license: "unknown"
stars: 3181
language: "Python"
created: "2026-10-30"
updated: "2026-12-22"
forks: 1508
open_issues: 5
commits_30d: 4
commit_cadence: "weekly"
commits_90d: 36
size_kb: 28606
archived: false
flags: ["unverified"]
risk_notes: "The README requires authorized security testing. The repository license is reported as unknown by the supplied repository metadata; confirm the license terms before use. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/RealMarvelX/status/2123890190829694999"]
fetched_at: "2026-12-26T04:46:59.651314+00:00"
---

# sapper-v2

## 出来ること

- 複数のAIエージェントを指揮役・将軍・兵士などに分け、作業の分担、直接の連絡、引き継ぎ、履歴の共有を行うためのオーケストレーション基盤。READMEでは、エージェントCLIやモデル、役割構成を切り替えられると説明されています。

## 目的・背景

- READMEによると、Tencent Cloudの攻防チャレンジCTFなどの競技シナリオ向けに設計されたプロジェクトです。一般用途へ転用する場合は、競技環境向けの設定や作業方針も変更する必要があると案内されています。README記載の大会成績は作者による報告で、ここでは独立検証していません。

## 依存関係

- READMEには、エージェントCLI、モデル、モデルゲートウェイ設定などを差し替える仕組みが記載されています。具体的な依存パッケージの一覧は、確認できたREADME本文からは確認できません。

## 実行条件

- READMEは、競技環境向けの構成では起動時に `BENCHMARK_BASE_URL` などのプラットフォーム環境変数を検査すると説明しています。競技プラットフォーム外で使う場合は、そのAPIを用意するかスタブを提供する必要があるとのことです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに示された起動例は `nuwa spawn --agent <cmd>` です。モデルは `--model` または `SAPPER_MODEL` で指定できます。競技環境外での利用では、環境接続やモデル関連の設定も利用シナリオに合わせて変更してください。

## 変更履歴

- 2026-12-26: 初回登録
