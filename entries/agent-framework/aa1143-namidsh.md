---
name: "NamiDSH"
genre: "agent-framework"
url: "https://github.com/aa1143/NamiDSH"
repo: "aa1143/NamiDSH"
license: "MIT"
stars: 300
language: "TypeScript"
created: "2026-11-05"
updated: "2026-11-05"
forks: 42
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 7
size_kb: 3123
archived: false
flags: ["unverified"]
risk_notes: "投稿はDeepSeek Harness 0.2.2-rc.2の更新情報を述べていますが、対象リポジトリはその本体ではなく、構造を学ぶためのミニ版NamiDSHです。投稿中のGitHubレビュー、AgentTeam、サイドバー端末などの機能は、このREADMEでは確認できません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/NFT_Chen/status/2120761848966643986"]
fetched_at: "2026-12-05T19:15:18.290502+00:00"
---

# NamiDSH

## 出来ること

- READMEによると、Cordis風のプラグイン基盤、LLM・セッション・ツール・Agentループなどを含むミニ版DeepSeek Harnessの構造を学べます。ブラウザーで動くAgentがあり、DeepSeek接続またはAPIキーなしのオフライン用モックモデルを選べます。READMEは、ミニ版CordisとDeepSeek Harness内のCordisについて14の互換シナリオで出力が一致すると説明しています。

## 目的・背景

- DeepSeek Harnessは規模が大きく直接読むのが難しいため、その基本構造を小さく再現し、各部のコードと対応関係を追えるようにする教育用プロジェクトです。

## 依存関係

- READMEは実行時依存がゼロで、Node.jsがTypeScriptを直接実行すると説明しています。npm installはpackages/*のリンクのみを行うと記載されています。

## 実行条件

- README記載の条件はNode.js 22.18以上です。DeepSeekを使う場合はAPIキーを設定します。APIキーなしではオフライン用モックモデルを使うと説明されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Node.js 22.18以上を用意し、リポジトリで `npm install` の後に `npm start` を実行します。DeepSeek接続時は `API_KEY` を設定して起動します。READMEには `BASE_URL`（既定値 `https://api.deepseek.com`）、`MODEL`（既定値 `deepseek-v4-flash`）、`PORT`、`WORKSPACE` を任意設定できるとあります。

## 変更履歴

- 2026-12-05: 初回登録
