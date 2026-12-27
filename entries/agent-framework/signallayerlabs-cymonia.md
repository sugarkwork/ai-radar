---
name: "CYMONIA"
genre: "agent-framework"
url: "https://github.com/SignalLayerLabs/CYMONIA"
repo: "SignalLayerLabs/CYMONIA"
license: "MIT"
stars: 16
language: "JavaScript"
created: "2026-09-11"
updated: "2026-12-22"
forks: 3
open_issues: 0
commits_30d: 61
commit_cadence: "daily"
commits_90d: 100
size_kb: 36504
archived: false
flags: []
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
risk_notes: ""
sources: ["https://x.com/Maxdkhye/status/2131685317631492152"]
fetched_at: "2026-12-27T10:37:51.213970+00:00"
---

# CYMONIA

## 出来ること

- READMEでは、AI住民が学習、避難場所の建設、JavaScriptによるシミュレーション変更を行う人工文明シミュレーションと説明されています。世界の状態はCloudflare Durable Objectが進行・保存し、PixiJS製Observerがチェックポイントを表示する構成です。ブラウザーを閉じても世界が継続することもREADMEに記載されています。これらはプロジェクトの説明であり、独立した動作検証結果ではありません。

## 目的・背景

- エージェントベースの人工生命シミュレーションで、住民の局所的な判断やプログラム実行を通じた振る舞いを扱うプロジェクトです。READMEは、モデル呼び出しの間もローカルな判断が続き、住民プログラムが隔離環境で実行される設計を説明しています。

## 依存関係

- 最初のローカル実験にはNode.js 22.13以上とGitが必要です。READMEによると、この実験には追加パッケージ、APIキー、Cloudflareアカウントは不要です。永続バックエンドとAIサービスの構成は別のデプロイガイドに案内されています。

## 実行条件

- README記載の最初の実験は、リポジトリを取得して `node examples/first-hour.mjs` を実行します。1時間分をメモリー上でシミュレーションし、開始シードは引数で変更できます。ビジュアルGenesis replayは `python3 -m http.server 8765 --directory site` で配信する静的スナップショットです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順:
```bash
git clone https://github.com/SignalLayerLabs/CYMONIA.git
cd CYMONIA
node examples/first-hour.mjs
```
シードを変える場合は `node examples/first-hour.mjs 42` を実行します。

## 変更履歴

- 2026-12-27: 初回登録
