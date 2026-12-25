---
name: "xiaohongshu-ops-skill"
genre: "other"
url: "https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill"
flags: ["unverified"]
risk_notes: "ライセンスは確認できない。対応OS、ブラウザーの具体的な要件、依存パッケージの版はREADMEに明記されていない。投稿・コメント返信・類似投稿の公開機能は作者の説明に基づく。カバー画像生成についてはGemini APIキーが必要と記載されており、無料利用の具体的な条件は不明。 GitHub APIでライセンスを確認できていません。"
repo: "Xiangyu-CAS/xiaohongshu-ops-skill"
stars: 2731
forks: 292
open_issues: 23
size_kb: 7737
language: "unknown"
created: "2026-02-16"
updated: "2026-03-19"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/Chenfacai0/status/2136227928425861453"]
fetched_at: "2026-12-25T04:20:30.448599+00:00"
---

# xiaohongshu-ops-skill

## 出来ること

- 小紅書の推薦フィードやアカウントを分析し、投稿テーマを提案する。分析結果と実施した操作をMarkdownで保存できると作者は説明している。投稿作成・公開、コメント返信、指定URLの画像と本文の取得、類似投稿の作成・公開もREADMEに記載されている。persona.mdでアカウントの方針や返信の語調を設定する。

## 目的・背景

- 小紅書の運用で、分析から企画、投稿、振り返りまでの手順を再利用するためのSkill。READMEには推薦フィードの分析、アカウント診断、テーマ提案、知識保存の依頼文と作者の実行例がある。

## 依存関係

- READMEではOpenClawとの組み合わせと、CDP（Chrome DevTools Protocol）によるブラウザー自動化を説明している。Codexからのインストール方法も記載されている。nano bananaによるカバー画像生成にはGemini APIキーが必要とされる。

## 実行条件

- ブラウザー自動化の初回利用時はQRコードでログインする。作者は以後の再認証は不要と説明している。OSやブラウザーの対応バージョンはREADMEからは確認できない。投稿や返信を依頼する場合は公開操作を伴うため、対象と内容を確認する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. OpenClawまたはCodexに「帮我安装这个skill，https://github.com/Xiangyu-CAS/xiaohongshu-ops-skill」と送る。ClawHubを使う場合はREADMEの `clawhub install xiaohongshu-ops` を参照する。
2. 小紅書を利用する初回にブラウザーでQRコードを読み取ってログインする。
3. 「帮我分析一下我小红书首页推荐流，为什么这些高赞笔记会被推荐给我？」と依頼して推薦フィードを分析する。
4. 必要に応じて「把这次分析结果和动作沉淀到知识库，方便后续复盘复用」と依頼し、分析結果を知識ベースに保存する。

## 変更履歴

- 2026-12-25: 初回登録
