---
name: "OpenEvals"
genre: "eval"
url: "https://github.com/langchain-ai/openevals"
repo: "langchain-ai/openevals"
license: "MIT"
stars: 1282
language: "Python"
created: "2025-02-08"
updated: "2026-12-25"
forks: 172
open_issues: 60
commits_30d: 22
commit_cadence: "daily"
commits_90d: 99
size_kb: 4448
archived: false
flags: ["unverified"]
risk_notes: "候補の投稿本文にあるverify_gate.py、diff検査、テスト実行、JSON判定の説明は、対象リポジトリのREADMEでは確認できません。投稿本文が示す内容とこのリポジトリの対応関係は不明です。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/kanta13jp1/status/2137423317766168825"]
fetched_at: "2026-12-28T18:14:33.376441+00:00"
---

# OpenEvals

## 出来ること

- LLMアプリの出力を評価するための評価器を作成できます。READMEには、LLMを判定役にする評価器、事前定義プロンプト、構造化出力・コード・エージェント軌跡などを対象にした評価機能が記載されています。

## 目的・背景

- READMEでは、従来のソフトウェアテストと同様に、本番運用に向けたLLMアプリの評価が重要であり、このパッケージはアプリ固有の評価を作るための出発点を提供すると説明されています。

## 依存関係

- Pythonはpipでopenevalsを導入します。TypeScriptはopenevalsと@langchain/coreを導入します。LLM-as-judge評価器はLLMクライアントが必要で、READMEでは既定でLangChainのチャットモデル統合を使い、langchain_openaiが同梱されると説明されています。OpenAIクライアントを直接使う場合はopenaiを導入する例があります。

## 実行条件

- READMEのQuickstart例はOpenAIのモデルを判定役に指定し、OPENAI_API_KEY環境変数を設定します。LLM-as-judgeを使わない評価器の実行条件は、ここで確認できる記載だけでは特定できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Pythonでは `pip install openevals`、TypeScriptでは `npm install openevals @langchain/core` を実行します。READMEの例では `create_llm_as_judge`（TypeScriptでは `createLLMAsJudge`）にプロンプトとモデルを渡して評価器を作り、inputsとoutputsを渡して評価結果を取得します。

## 変更履歴

- 2026-12-28: 初回登録
