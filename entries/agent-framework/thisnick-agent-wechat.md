---
name: "Agent WeChat"
genre: "agent-framework"
url: "https://github.com/thisnick/agent-wechat"
repo: "thisnick/agent-wechat"
license: "MIT"
language: "Rust"
created: "2026-02-01"
updated: "2026-12-27"
forks: 1228
open_issues: 57
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 992329
archived: false
flags: ["unverified"]
risk_notes: "機能範囲や対応環境はREADMEの記述に基づきます。実機での動作は独立に確認していません。"
stars: 2580
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/yttySs/status/2137239162176827520"]
fetched_at: "2026-12-28T05:35:27.366302+00:00"
---

# Agent WeChat

## 出来ること

- READMEでは、WeChatのデスクトップクライアント、CLI、HTTP/WebSocket API、OpenClawプラグインを提供すると説明されています。DM・グループ、画像・動画・音声、Moments、Favorites、連絡先やグループ管理などを扱えます。検索対象はローカル保存済みの履歴です。OpenClawの通話は音声のみ、課金ステッカーパックは非対応と記載されています。

## 目的・背景

- 公式WeChatアプリを起動せずに、デスクトップ、CLI、API、AIエージェントからWeChatを利用するためのオープンソースクライアントとして説明されています。READMEはRustでWeChatと直接通信し、GUI操作やRPAに依存しない設計を掲げています。

## 依存関係

- デスクトップ版はインストーラーにUI、`wx` CLI、FFmpegを同梱するとREADMEにあります。デーモン上で音声・動画を扱う場合はFFmpegのインストールが必要です。CLIの例ではnpm経由で`@agent-wechat/cli`をインストールします。

## 実行条件

- READMEのデスクトップ手順ではGitHub Releasesからインストーラーを取得し、端末でのサインインを承認します。CLI/APIの例では`wx serve`を起動します。OpenClaw連携は`@agent-wechat/agent-wechat`プラグインをインストールして設定します。公式Linuxプロファイルを使う場合、対応プロファイルは公式アプリを閉じた状態で読み書きし、同時書き込みは1つに制限されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- CLI/APIのREADME記載例：`npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli`を実行し、`wx serve`でサーバーを起動。別の端末で`wx auth login`を実行してサインインし、`wx chats list`などのコマンドを利用します。

## 変更履歴

- 2026-12-28: 初回登録
