---
name: "BYO-LLM-WIKI"
genre: "rag"
url: "https://github.com/Lyra-stellAI/BYO-LLM-WIKI"
flags: ["unverified"]
risk_notes: "RAGにはチャットモデルの提供元にかかわらずOPENAI_API_KEYが必要。Claude Code経由のスキル生成にはCLIが必要。日本語の入力・出力対応は提示READMEでは確認できない。ライセンス条件は取得済み情報では不明。更新履歴は直近90日間のコミットが0件。 GitHub APIでライセンスを確認できていません。"
repo: "Lyra-stellAI/BYO-LLM-WIKI"
stars: 265
forks: 5
open_issues: 3
size_kb: 11815
language: "Python"
created: "2026-05-18"
updated: "2026-07-29"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/AKhomssi/status/2133995461191008520"]
fetched_at: "2026-12-23T12:48:31.460041+00:00"
---

# BYO-LLM-WIKI

## 出来ること

- READMEによると、Webページ、ファイル、メモを取り込み、出典付き回答、階層型知識グラフ、要約ページを生成する。FlaskのWeb UI、JSON API、runner.py CLIを提供する。外部MCPツールとの接続とMCPサーバーとしての公開にも対応するとされ、書き込みは既定で拒否される。

## 目的・背景

- 個人の資料をローカルに保存し、検索と整理をLLMエージェントで支援する。READMEではLangChainのllm-wikiに着想を得たと説明している。検索にはセクションとチャンクの二層HNSW索引を使い、知識グラフは重複統合やトピック整理に利用する。

## 依存関係

- requirements.txtの依存パッケージをインストールする。READMEにはFlask、deepagents、OpenAI embeddings、LangGraphなどが登場する。RAGにはOpenAIのtext-embedding-3-small用キーが必要。Claude Codeを使う生成方式ではClaude Code CLIを subprocess として利用する。RAGASの評価指標にはragasを追加する。

## 実行条件

- READMEの起動例はBash向け。Pythonの仮想環境を作り、.envに少なくとも一つのプロバイダーキーを設定する。RAGを使う場合はOPENAI_API_KEYも必要。状態はdata/配下に保存され、クラウド利用は任意と説明されている。Windows固有の手順とPythonの最低バージョンは提示箇所では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順。
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```
.envにプロバイダーキーを設定する。RAG用にはOPENAI_API_KEYを設定する。
```bash
python app.py
```

## 変更履歴

- 2026-12-23: 初回登録
