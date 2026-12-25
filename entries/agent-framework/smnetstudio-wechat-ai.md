---
name: "WeChat-AI"
genre: "agent-framework"
url: "https://github.com/SMNETSTUDIO/WeChat-AI"
repo: "SMNETSTUDIO/WeChat-AI"
license: "Apache-2.0"
stars: 2040
language: "TypeScript"
created: "2026-08-10"
updated: "2026-12-25"
forks: 1292
open_issues: 1
commits_30d: 29
commit_cadence: "daily"
commits_90d: 89
size_kb: 1236
archived: false
flags: ["unverified"]
risk_notes: "README将许可证标为 Apache-2.0 with Commons Clause，并明确限制为个人/非商业用途，禁止收费、付费托管/支持及商业产品转售；使用前需核对 LICENSE 的完整条款。微信 iLink 协议基于实测行为且可能变化。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/fhwofjow51260/status/2133178758945505708"]
fetched_at: "2026-12-25T21:35:59.177461+00:00"
---

# WeChat-AI

## 出来ること

- READMEによると、Tencent iLink経由の自托管微信ロールプレイ対話、LINUX DO OAuth、QRコードによるBot追加、ユーザー承認、ペルソナ設定、遠端Redis保存、OpenAI互換LLM、日次Token統計、画像理解（VISION_ENABLED、既定で無効）、微信組み込み音声文字起こし、表情画像返信、联网搜索、Chatflow可視化編排に対応。これらはREADMEの機能説明であり、独立した動作確認は行っていない。

## 目的・背景

- 微信上で利用する自托管のロールプレイチャットボットサービス。READMEはTencent iLinkへの接続、遠端Redisへのデータ保存、LINUX DO OAuth認証を説明している。個人Botにはレート制限や停止のリスクがあるとし、既定で承認ユーザーのみ対話可能と記載。ロールプレイ内容はLLM APIへ送信されるため、プライバシー評価が必要。

## 依存関係

- READMEのローカル開発手順では pnpm、Redis（Upstash利用時は rediss://）、LLM APIキー、LINUXDO_* と LINUXDO_ADMIN_IDS の設定が必要。ユーザー指定LLMや联网搜索には別途デプロイする huggingface/wechat-ai-tools と TOOLS_BASE_URL、TOOLS_API_KEY を案内。Docker構成も提供される。

## 実行条件

- READMEに記載された手順は、リポジトリを取得した環境で `pnpm install`、`.env.example` から `.env` を作成して必須値を設定し、`pnpm db:seed`、`pnpm diag`、`pnpm dev` を実行するもの。Dockerでは `.env` 設定後に `docker compose up -d --build`。OSや必要なNode.js/pnpmのバージョンは提示されたREADME本文に記載がない。

対応言語: README列出中文与英文功能说明；这是文档语言，不足以确定聊天输入/输出支持的自然语言。模型能力和用户配置可能影响对话语言。（出典: https://github.com/SMNETSTUDIO/WeChat-AI）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ローカル開発: `pnpm install` → `.env.example` を `.env` に複製して REDIS_URL、LLM_API_KEY、LINUXDO_*、LINUXDO_ADMIN_IDS を設定 → `pnpm db:seed` → `pnpm diag` → `pnpm dev`。Docker: `.env` を設定後 `docker compose up -d --build`。联网搜索やユーザー指定LLMを使う場合は、READMEに従って huggingface/wechat-ai-tools を別途デプロイし、TOOLS_BASE_URL と TOOLS_API_KEY を設定する。

## 変更履歴

- 2026-12-25: 初回登録
