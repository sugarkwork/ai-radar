---
name: "WeCom Notify (wechat-notify-agent)"
genre: "mcp-server"
url: "https://github.com/xuliang2024/wechat-notify-agent"
repo: "xuliang2024/wechat-notify-agent"
license: "MIT"
stars: 463
language: "Python"
created: "2026-11-30"
updated: "2026-12-01"
forks: 63
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 2046
archived: false
flags: ["unverified"]
risk_notes: "README内の「無料」「信頼性」「個人微信へ直達」等の効果・利用条件はプロジェクト作者の説明であり、独立検証されていない。添付READMEでは一部URLが伏せられており、公開URLや実際の通知経路はここでは確認できない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/beautysheep1/status/2138426408007503882"]
fetched_at: "2026-12-31T18:47:42.978038+00:00"
---

# WeCom Notify (wechat-notify-agent)

## 出来ること

- 企業微信通知ゲートウェイをセルフホストし、HTTP API経由でメッセージを送る構成をREADMEが説明している。README記載の接続例はClaude CodeのStop Hook、Python標準ライブラリ、curl/GitHub Actions。キュー処理にはPostgreSQLを使い、READMEではPythonとPostgreSQLが依存要素として挙げられている。

## 目的・背景

- 長時間のAIエージェント作業、学習ジョブ、CI/CD、サーバーアラート等の完了・状態通知を個人微信または企業微信群へ送るための、自托管可能な通知ゲートウェイとして紹介されている。無料・信頼性・微信への到達性に関する記述は作者の説明で、独立確認はされていない。

## 依存関係

- READMEではPythonとPostgreSQLを使用し、Docker Composeによる起動例を示している。自托管手順の前提はDockerとDocker Composeのインストール。

## 実行条件

- READMEのDocker手順は、DockerとDocker Composeが導入済みの環境を前提とし、PostgreSQLとサービスを起動する。企業微信アプリ経由の送信では、サーバーの公開IPを企業微信管理画面の「企業可信IP」に登録する必要があると記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: リポジトリをcloneしてディレクトリへ移動し、`.env.example`を`.env`へコピーして暗号化キーとDBパスワードを設定、`docker compose up -d`で起動する。続いてREADMEの健康確認例を実行し、コンソールの案内に従って通知チャネルを設定する。

## 変更履歴

- 2026-12-31: 初回登録
