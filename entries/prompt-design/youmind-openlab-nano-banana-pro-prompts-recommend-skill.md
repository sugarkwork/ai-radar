---
name: "Nano Banana Pro Prompts Recommend Skill"
genre: "prompt-design"
url: "https://github.com/YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill"
repo: "YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill"
license: "unknown"
stars: 1956
language: "TypeScript"
created: "2026-01-21"
updated: "2026-11-28"
forks: 210
open_issues: 5
commits_30d: 10
commit_cadence: "weekly"
commits_90d: 100
size_kb: 513986
archived: false
flags: ["unverified"]
risk_notes: "READMEはMITライセンスを表示していますが、取得済み資料にLICENSE本文がなく、ライセンス条件は確認できていません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/0xGky/status/2135247713151439026"]
fetched_at: "2026-12-22T21:29:38.412956+00:00"
---

# Nano Banana Pro Prompts Recommend Skill

## 出来ること

- READMEによると、Nano Banana Pro（READMEではGemini画像生成モデルと説明）向けのプロンプトライブラリから用途に合う候補を検索・推薦し、必要に応じて利用者の文章や台本に合わせてプロンプトを調整するAIエージェントスキルです。READMEは、最大3件の推薦に英語のプロンプト、翻訳された説明、サンプル画像、参照画像の要否を含めると説明しています。これらはREADMEに記載された機能説明で、独立した動作確認ではありません。

## 目的・背景

- READMEは、用途別に整理された10,000件以上のプロンプトから、利用者の要望に合うものを探すためのスキルとして紹介しています。プロンプトはYouMind.comが公開コミュニティから収集し、GitHub Actionsで1日2回同期するとREADMEに記載されています。件数や同期状況は独立確認していません。

## 依存関係

- 利用者向けのインストール手順として、OpenClawでは `clawhub install nano-banana-pro-prompts-recommend`、Claude CodeやCursor、Codex、Gemini CLI、Windsurf向けには `npx skills i YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill`、openskillsでは `npx openskills install YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill` がREADMEに記載されています。開発時の前提はNode.js 20以上とpnpmです。

## 実行条件

- READMEは、カスタムスキルに対応するAIアシスタントでの利用を案内し、OpenClawとClaude Codeの導入方法を例示しています。画像生成はYouMind.com上で直接行う場合にYouMindアカウントが必要とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- OpenClawでは `clawhub install nano-banana-pro-prompts-recommend` を実行します。Claude Codeなどでは `npx skills i YouMind-OpenLab/nano-banana-pro-prompts-recommend-skill` を実行する手順がREADMEにあります。導入後は、必要な画像の用途を自然文で伝えてプロンプト候補を検索する方法が記載されています。

## 変更履歴

- 2026-12-22: 初回登録
