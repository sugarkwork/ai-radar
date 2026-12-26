---
name: "price-monitor — 电商价格监控助手"
genre: "other"
url: "https://github.com/Kumagt/price-monitor"
repo: "Kumagt/price-monitor"
license: "MIT"
stars: 41
language: "Python"
created: "2026-03-12"
updated: "2026-05-10"
forks: 5
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 244
archived: false
flags: ["unverified"]
risk_notes: "READMEでは公式APIはMockの占位実装で、価格取得には買手APIを使い、邀请码なしでは価格を查询できないと記載。対応 платформー表では淘宝/天猫・京东・拼多多・抖音・快手が接入済みで、残る5平台は框架のみ。無料APIや限免ゲームの監視機能はREADMEで確認できない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/WuBistro2/status/2133082136739484112"]
fetched_at: "2026-12-26T04:38:11.604102+00:00"
---

# price-monitor — 电商价格监控助手

## 出来ること

- READMEの説明では、淘宝/天猫・京东・拼多多・抖音・快手の商品価格を監視し、目標価格や価格変化を確認できる。監視一覧、価格履歴、トレンド、線形回帰による予測、複数ソース比較、低価格ランキング、Webhook/メール通知を備えるとされる。Web UIとBearer Token対応のREST APIも記載されている。公式APIはMockの占位実装で、READMEは買手APIを実データソースとして説明している。

## 目的・背景

- EC商品の価格変化を追跡し、値下がり通知や価格情報の管理を行うためのPythonリポジトリ。X投稿は無料API・ゲーム配布の監視について述べているが、このREADMEで確認できる対象はEC商品価格であり、投稿の用途との一致は確認できない。

## 依存関係

- READMEに記載された実行条件はPython 3.11以上とuv runコマンド。その他の依存パッケージの詳細は、提供されたREADME本文では確認できない。

## 実行条件

- READMEの手順は、ClawHubからのインストールまたはGit clone後、`uv run scripts/main.py`で実行する形。商品価格の取得には買手APIが使われ、邀请码は任意設定だが、READMEによれば未設定時は価格を查询できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) `clawhub install price-monitor`またはGit cloneで取得。2) 必要なら`.env`に`MAISHOU_INVITE_CODE`を設定。3) `uv run scripts/main.py add --source=1 --id=12345678 --name="iPhone 16" --target_price=5000`で監視商品を登録。4) `uv run scripts/main.py check --all`で確認。定期実行はREADMEにLinux/macOSのcrontabとWindows Task Schedulerの例がある。

## 変更履歴

- 2026-12-26: 初回登録
