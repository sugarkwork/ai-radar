---
name: "Siri 大模型（Siri 大模型）"
genre: "other"
url: "https://github.com/SirilLM/siri-llm"
flags: ["unverified"]
risk_notes: "READMEによると、Quantumult Xはインポート後の実行、Stashは実機動作が未確認で、設定パネルの新UIも実機未確認。これらの環境での再現性は確認されていない。"
repo: "SirilLM/siri-llm"
stars: 2498
forks: 297
open_issues: 25
size_kb: 1279
language: "JavaScript"
created: "2026-12-16"
updated: "2026-12-20"
archived: false
license: "MIT"
commits_30d: 56
commits_90d: 56
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2134275110962184631"]
fetched_at: "2026-12-21T20:02:05.409721+00:00"
---

# Siri 大模型（Siri 大模型）

## 出来ること

- 作者のREADMEでは、Surge、Loon、Quantumult X、Stash、Shadowrocket向けに、Siriの一般質問、作図、文章作成、視覚機能をカスタム大規模言語モデルへ接続できるとしている。Grok、Claude、GPT、Gemini、DeepSeek、およびOpenAI互換・Claude形式の中継に対応すると説明。機能ごとの切り替えや、対応モデル・中継でのウェブ検索、画像をもとにした編集機能も記載されている。これらはREADME上の機能説明であり、環境ごとの動作保証ではない。

## 目的・背景

- 作者は、サーバーを自前で用意せず、Siriの質問や作図などを利用者のモデルへ接続する用途として説明している。

## 依存関係

- 利用するプロキシアプリと、そのMITM機能・証明書信頼設定が必要。READMEに明記された版条件は、Stashの覆写パラメータが5.0以上、ShadowrocketのWebViewスクリプトが2.2.78以上。モデル接続には利用者が設定するモデルやサービス提供者が関係するが、料金・アカウント条件はREADMEに記載されていない。

## 実行条件

- iOSの設定から千问の「反馈与申诉」を開いて設定パネルへ進む手順がREADMEにある。Surge、Loon、Stashではモジュール・プラグイン・覆写パラメータからの設定も案内されている。READMEはSurgeとLoonの一部機能、Shadowrocketの一部機能などの実機確認を投稿者・協力者の報告として記載する一方、Quantumult Xのインポート後の実行とStashの実機動作は未確認としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 使用する対応アプリでMITMを有効にし、証明書を信頼する。2. README記載のアプリ別モジュール、プラグイン、遠隔リライトまたは覆写を導入する。3. iOS設定 → 千问 → 反馈与申诉から設定パネルを開き、モデル、キー、プロンプト、機能スイッチを設定する。READMEには各配布設定ファイルのURLが掲載されている。

## 変更履歴

- 2026-12-22: 初回登録
