---
name: "Root Agent — Grok Bot skill framework"
genre: "agent-framework"
url: "https://github.com/MrBekoX/root-agent-skill-framework"
repo: "MrBekoX/root-agent-skill-framework"
license: "MIT"
stars: 57
forks: 15
open_issues: 1
size_kb: 669
language: "Python"
created: "2026-09-13"
updated: "2026-12-14"
archived: false
commits_30d: 4
commits_90d: 50
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "READMEによると、ソース検証とローカルツールテストは通過しているが、ライブのGrok Bot動作と共有リンク先の設定が現行ソース版に対応するかは未検証。記載された構成や機能の実用性・再現性も独立確認されていない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/RealMarvelX/status/2122628693847634010"]
fetched_at: "2026-12-22T21:01:53.211613+00:00"
---

# Root Agent — Grok Bot skill framework

## 出来ること

- READMEの説明では、Root Agentはユーザーの単一窓口となり、依頼の明確化、作業規模に応じたBot構成の選択・作成、適切な担当への委任、成果物の確認と根拠を添えた報告を担う。調査・コーディング・コンテンツ制作・分析などの実作業は専門Botが担当する設計。

## 目的・背景

- 専門Botを使う複数段階の作業を、ユーザーが毎回チーム設計やBot作成を行わずに依頼できるようにする、Grok Bot向けのプロンプト・スキル設計プロジェクト。READMEは、段階制の構成、担当者の確認、委任、独立レビュー、成果報告までの流れを説明している。

## 依存関係

- Grok Bot向け。READMEによれば、このリポジトリはコードプロジェクトではなく、説明文・スキル・テンプレートをGrok BotにコピーするかBotに添付して使う。

## 実行条件

- READMEの案内では、Root Agentの共有リンクを開いて「Add to Grok Bot」を選ぶ。READMEには、テンプレート文書をBotへコピーまたは添付する方式も記載されている。ライブ動作と共有リンク先の現行設定はREADMEで未検証と明記されている。

対応言語: READMEの記述では、Botへの入力テキストは英語で、Botはユーザーの言語で返信する。対応言語の一覧は示されていない。（出典: https://github.com/MrBekoX/root-agent-skill-framework）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: 1) Root Agentの共有リンク（https://x.ai/bot/1pTKHkJIEgxD9MjlPYE4P）を開く。2) 「Add to Grok Bot」を選ぶ。テンプレートを直接設定する場合は、canonical sourceとされる`root-agent-template/`内の説明・スキル文書を利用する。

## 変更履歴

- 2026-12-22: 初回登録
