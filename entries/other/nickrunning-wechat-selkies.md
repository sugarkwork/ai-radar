---
name: "WeChat Selkies"
genre: "other"
url: "https://github.com/nickrunning/wechat-selkies"
flags: ["unverified"]
risk_notes: "APIとデスクトップは同じ認証情報を使用する。外部公開時のアクセス制限は別途必要。AI Agentによる操作の成功率や自動返信の再現性は未確認。"
repo: "nickrunning/wechat-selkies"
stars: 5246
forks: 706
open_issues: 18
size_kb: 187
language: "Python"
created: "2025-10-12"
updated: "2026-12-10"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 13
commit_cadence: "weekly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Manorgw/status/2135668736480686173"]
fetched_at: "2026-12-23T10:25:25.389828+00:00"
---

# WeChat Selkies

## 出来ること

- READMEによると、公式Linux版WeChat/QQをDockerに収容し、Selkies WebRTC経由でブラウザーから操作できる。設定・チャット履歴の永続化、ファイル転送、AMD64/ARM64対応を説明している。APIでは指定会話を開く、画面に表示されたメッセージを読む、指示に従って送信する操作を提供するとしている。

## 目的・背景

- サーバー上のWeChat/QQをローカルへのクライアント導入なしで利用する構成。Agent向けにはブラウザー操作に加え、HTTP Basic認証のAPIとインストール可能なスキルを用意している。

## 依存関係

- Docker、Docker Compose、WebRTC対応ブラウザー。Agent用スキルのインストールコマンドにはNode.js 22.20以上が必要とREADMEに記載。HTTP呼び出し可能なAgentにSKILL.mdを直接渡す方法も記載されている。

## 実行条件

- 非空のPASSWORDを設定する。標準ポートはHTTP 3000、HTTPS 3001。設定保存先は/config。WeChatへのログインはブラウザーのデスクトップから行う。APIはデスクトップURLに/api/pelorus/を付けた場所で、Web UIと同じ認証情報を使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `.env` に `PASSWORD` を設定する。
2. `docker run -it --env-file .env -p 3001:3001 -v ./config:/config ghcr.io/nickrunning/wechat-selkies:latest` を実行する。
3. `https://<サーバーIP>:3001` を開き、WeChatにログインする。
4. Agent連携が必要なら、Node.js 22.20以上の環境で `npx skills add nickrunning/wechat-selkies --skill wechat-selkies` を実行し、AgentにHTTPSデスクトップURLと認証情報を設定する。

## 変更履歴

- 2026-12-23: 初回登録
