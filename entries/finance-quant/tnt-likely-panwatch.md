---
name: "PanWatch"
genre: "finance-quant"
url: "https://github.com/TNT-Likely/PanWatch"
repo: "TNT-Likely/PanWatch"
flags: ["unverified"]
risk_notes: "READMEはTradingAgentsによる分析が3〜5分で届くと説明しているが、所要時間や分析の有効性は独立に確認していない。ETFの保有銘柄・NAV・手数料・トラッキングエラーは構造化データとして未提供で、ペーパートレードではETF固有のT+0例外と手数料体系をモデル化していない。"
stars: 2567
forks: 460
open_issues: 67
size_kb: 22155
language: "Python"
created: "2026-01-23"
updated: "2026-11-24"
archived: false
license: "MIT"
commits_30d: 51
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/NFT_Chen/status/2119747321173033095"]
fetched_at: "2026-11-24T15:24:05.700186+00:00"
---

# PanWatch

> 出典の確認日時: 2026-11-24 15:23 UTC ～ 2026-11-24 15:24 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、中国本土・香港・米国市場の株式と上場ETFを検索・監視し、複数の証券口座の保有銘柄や損益を管理できる。テクニカル、センチメント、ニュース、ファンダメンタルズの分析、条件を組み合わせた価格アラート、シグナルに基づくペーパートレード、通知にも対応すると説明されている。TradingAgentsを用いた深掘り分析と、Telegram、WeCom、DingTalk、Feishu、Bark、Webhookへの通知機能も記載されている。

## 目的・背景

- 株式ポートフォリオの監視と調査を自分でホストして行うためのアプリ。READMEは、保有銘柄からTradingAgentsの分析を開始し、強気・弱気の議論やリスクレビューを経た判断メモを受け取る使い方を紹介している。所要時間の説明は配布者による記載で、独立確認ではない。

## 依存関係

- READMEは、OpenAI互換プロバイダーまたはOllama経由のローカルモデルを利用できると説明している。AI調査にはTradingAgentsを使用する。必要なプロバイダー、モデル、データソースの具体的な組み合わせは構成による。

## 実行条件

- Dockerで起動する手順がREADMEに掲載されている。例ではコンテナの8000番ポートを公開し、`panwatch_data`ボリュームを`/app/data`にマウントする。バックグラウンドスケジュールや通知の静穏時間には`TZ`を明示するよう案内されている。イメージの既定タイムゾーンは`Asia/Shanghai`で、ホストのタイムゾーンは自動検出しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例に従い、`docker run -d --name panwatch --restart unless-stopped -e TZ=Asia/Shanghai -p 8000:8000 -v panwatch_data:/app/data sunxiao0721/panwatch:latest`で起動する。Web画面でログイン情報を作成し、Settings → AI Servicesでプロバイダーと既定モデルを設定して接続テストを行う。READMEは、最初の分析を明示的に生成する操作がモデルの利用枠を消費すると説明している。

## 変更履歴

- 2026-12-05: 初回登録
