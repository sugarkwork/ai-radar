---
name: "Hyper-Extract"
genre: "rag"
url: "https://github.com/yifanfeng97/Hyper-Extract"
repo: "yifanfeng97/Hyper-Extract"
license: "unknown"
stars: 4262
language: "Python"
created: "2026-01-07"
updated: "2026-11-05"
forks: 491
open_issues: 5
commits_30d: 37
commit_cadence: "daily"
commits_90d: 100
size_kb: 37589
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはREADMEのバッジがApache 2.0を示す一方、取得済みGitHub APIのlicense値はunknown。ライセンスの確定状況は未確認。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119756889680470287"]
fetched_at: "2026-11-24T18:12:19.097670+00:00"
---

# Hyper-Extract

> 出典の確認日時: 2026-11-24 18:11 UTC ～ 2026-11-24 18:12 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、PDF、Word、PowerPoint、Excel、HTML、EPUBなどの文書を取り込み、9種類の知識構造と80以上のYAMLテンプレートを使って知識を抽出できる。抽出した知識の検索・可視化、Obsidian向けMarkdownとwikilinkへの出力、文書の追加更新、出典監査、文書単位のロールバックに対応すると説明されている。利用にはfunction calling対応モデルが必要。

## 目的・背景

- 文書を構造化された知識に変換し、検索や知識ベースの更新・監査に使うためのCLIとして説明されている。

## 依存関係

- READMEにはLangChain structured outputのfunction callingを使用するとある。LLMと埋め込みモデルをプロバイダー設定する必要があり、OpenAIやAlibaba Bailianは両方を提供し、Anthropic、Google Gemini、DeepSeekはLLMのみのため別途埋め込みプロバイダーが必要と説明されている。追加形式の取り込みには`hyperextract[ingest]`をインストールする。

## 実行条件

- Python 3.11以上。CLIは`uv tool install hyperextract`または`pipx install hyperextract`で導入する手順がある。モデルはfunction callingに対応している必要があり、ローカルvLLM利用例にはGPUが必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README例では、`uv tool install hyperextract`で導入し、`he config init -p openai -k YOUR_OPENAI_API_KEY`でプロバイダーを設定する。次に`he parse examples/en/tesla.md -t general/biography_graph -o ./output/ -l en`で抽出し、`he search ./output/ "What are Tesla's major achievements?"`で検索、`he show ./output/`で可視化する。

## 変更履歴

- 2026-12-05: 初回登録
