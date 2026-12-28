---
name: "闲鱼管理系统（xianyu-auto-reply-fix）"
genre: "agent-framework"
url: "https://github.com/GuDong2003/xianyu-auto-reply-fix"
repo: "GuDong2003/xianyu-auto-reply-fix"
license: "AGPL-3.0"
stars: 3286
language: "Python"
created: "2026-01-24"
updated: "2026-12-28"
forks: 646
open_issues: 5
commits_30d: 63
commit_cadence: "daily"
commits_90d: 100
size_kb: 10383
archived: false
flags: ["unverified"]
risk_notes: "README 标注仅供学习研究，要求使用者自行确认用途符合当地法律法规和平台规则。项目作者说明平台接口、风控规则和页面结构可能变化，功能可能中断且不构成维护承诺。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Chenfacai0/status/2125395795759214664"]
fetched_at: "2026-12-28T09:35:27.962618+00:00"
---

# 闲鱼管理系统（xianyu-auto-reply-fix）

## 出来ること

- README によると、多ユーザー・多アカウント管理、キーワード返信、デフォルト返信、商品指定返信、画像キーワード返信、AI 自動返信、自動発貨、商品情報収集、注文管理、通知、ログ監視に対応します。Docker Compose とローカル実行の手順が記載されています。

## 目的・背景

- README は、闲鱼（Xianyu）のアカウント・メッセージ・商品・注文を管理するシステムとして説明しています。作者は学習・研究用途と位置づけ、闲鱼・阿里巴巴とは無関係の非公式プロジェクトと明記しています。

## 依存関係

- README が挙げる構成要素は FastAPI、SQLite、Playwright、Uvicorn、Python 3.11 以上、Bootstrap 5、JavaScript、Chart.js、DrissionPage などです。ローカル実行では requirements.txt のインストール後に `playwright install chromium` を実行する手順です。

## 実行条件

- README のローカル実行手順は Python 3.11 以上、仮想環境、requirements.txt の依存関係、Playwright の Chromium を前提とします。Docker Compose による起動方法も掲載されています。正式またはネットワーク公開環境では初期パスワードと JWT キーの上書き、管理画面への HTTPS リバースプロキシ利用などをREADMEが求めています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル実行: リポジトリを clone してディレクトリへ移動し、`python -m venv venv` で仮想環境を作成して有効化、`pip install --upgrade pip`、`pip install -r requirements.txt`、`playwright install chromium` を実行し、`python Start.py` で起動します。Docker Compose では clone 後に `docker compose up -d` を実行します。

## 変更履歴

- 2026-12-28: 初回登録
