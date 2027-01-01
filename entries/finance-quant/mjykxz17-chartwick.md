---
name: "Chartwick"
genre: "finance-quant"
url: "https://github.com/mjykxz17/chartwick"
repo: "mjykxz17/chartwick"
license: "MIT"
stars: 10
language: "Go"
created: "2026-12-23"
updated: "2026-12-30"
forks: 5
open_issues: 9
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 13609
archived: false
flags: ["unverified"]
risk_notes: "READMEは市場データの多くが公式インターフェースではなく、変更・拒否される可能性や提供元の利用条件を明記。運用者が各データ提供元の条件とデータ権利を確認する必要がある。米国株価には最大15分の遅延がある場合があり、データセンターからYahoo Financeに拒否されることがある。Safari/iPhone、実サービス経由のプッシュ通知・メールは未テスト。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/_zheergen/status/2137714274059616551"]
fetched_at: "2027-01-01T06:38:22.026040+00:00"
---

# Chartwick

## 出来ること

- 個人サーバー上で動作する市場チャート・監視Webアプリ。ブラウザーでデスクトップとスマートフォンから利用でき、英語・中国語表示に対応するとREADMEに記載。21種類のチャート、最大16チャートの連動表示、描画、バー再生、Pine Scriptによる指標・戦略の編集、戦略テスター、ペーパートレード、ポートフォリオ、スクリーナー、ヒートマップ、市場幅分析、企業情報・ニュース・経済カレンダー、37件の世界経済指標を備えると説明されている。239指標はPythonによる独立計算と照合したとREADMEが述べ、指標は閲覧・変更可能なPine Scriptとして提供される。データは含まれず、サーバーが外部ソースへ問い合わせる。

## 目的・背景

- 自分のサーバーでチャート、指標、アラート、スクリーナー、ポートフォリオをまとめて使う個人向けの市場監視環境。TradingViewとは非提携とREADMEに明記。チャート描画にはTradingViewのオープンソースLightweight Chartsを使用し、Pineエンジンと市場データパッケージはOpenBar由来と説明されている。

## 依存関係

- Docker利用時はリポジトリをcloneしてDocker Composeでビルド・起動する手順。Dockerを使わない場合はGo 1.27.3、Node.js 22.12以降、makeが必要。Linuxでビルド・テストしたとREADMEに記載。外部市場データ提供元への接続が必要で、提供元の多くは非公式インターフェースとされる。

## 実行条件

- Linux上でのビルド・テストをREADMEで確認。Docker利用時はclone後に `docker compose up -d --build` を実行し、セットアップコードを取得して初期パスワードを設定する。非Dockerでは必要ツールを用意して `make run` を実行する。SafariとiPhone、実サービス経由のプッシュ通知・メールは未テストとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順: `git clone https://github.com/mjykxz17/chartwick.git && cd chartwick`、続けて `docker compose up -d --build`。`docker compose exec chartwick cat /data/setup-code` でセットアップコードを取得し、Web画面で一度だけパスワードを設定する。

## 変更履歴

- 2027-01-01: 初回登録
