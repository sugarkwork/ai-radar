---
name: "AI Copywriter Agent"
genre: "coding-agent"
url: "https://github.com/pedrocunha-dev/ai-copywriter-agent"
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、ライセンス条件は不明。実用性・再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
repo: "pedrocunha-dev/ai-copywriter-agent"
stars: 0
forks: 0
open_issues: 0
size_kb: 236
language: "Python"
created: "2026-05-23"
updated: "2026-05-23"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/itsak1to/status/2132616692366704759"]
fetched_at: "2026-12-26T17:42:36.543829+00:00"
---

# AI Copywriter Agent

## 出来ること

- READMEによると、話題を入力してウェブ調査レポートを取得し、Reels/TikTok、YouTube Shorts、LinkedIn、Threads向けの形式を選び、登録済みクリエイターの文字起こし例を意味検索して文体を参照したフックとスクリプトを生成する構成。READMEは10件以上のフック生成を説明している。生成品質や作者の文体再現度は独立確認していない。

## 目的・背景

- SNS投稿用スクリプトを、選択したクリエイターの文字起こし例を検索して文体の参考にしながら作るエージェントとしてREADMEで説明されている。

## 依存関係

- README記載の構成要素はAgno、OpenAI、Groq Whisper、ChromaDB、Tavily、Gradio。依存関係のインストールにはuvを使う。新しい動画の文字起こしにはffmpegが必要。

## 実行条件

- Python 3.12以上、uvが必要。READMEの手順では`.env`に`OPENAI_API_KEY`、`GROQ_API_KEY`、`TAVILY_API_KEY`を設定する。Gradio UIは`uv run python ui.py`で起動し、既定ポートは7860。READMEはAgno Playgroundを`uv run python agent.py`で起動する方法も記載している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `uv sync`で依存関係を入れる。2. `.env`にREADME記載の3つのAPIキーを設定する。3. 同梱の`transcriptions.json`から`uv run python rag_indexer.py`でChromaDBインデックスを構築する。4. `uv run python ui.py`でGradio UIを起動する。新しいクリエイターを追加する場合は`videos/<creator_name>/`に`.mp4`を置き、`uv run python transcripter.py`で文字起こしし、インデックスを再構築する。

## 変更履歴

- 2026-12-26: 初回登録
