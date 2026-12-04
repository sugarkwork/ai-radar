---
name: "Genkit"
genre: "agent-framework"
url: "https://github.com/genkit-ai/genkit"
repo: "genkit-ai/genkit"
license: "Apache-2.0"
stars: 6675
language: "TypeScript"
created: "2024-04-29"
updated: "2026-12-03"
forks: 900
open_issues: 603
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 276030
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/jackluos3lpo/status/2128044576112038355"]
fetched_at: "2026-12-03T03:44:45.178232+00:00"
---

# Genkit

## 出来ること

- JavaScript/TypeScript、Go、Python、Dart向けSDKを使って、複数のAIモデルプロバイダーを統一APIから利用できる。テキスト・画像生成、構造化データ生成、ツール呼び出し、プロンプトテンプレート、チャット、AIワークフロー、RAGを実装できる。CLIとローカルDeveloper UIでフローやプロンプトの実行・評価・デバッグも行える。

## 目的・背景

- サーバー側を中心に、AI機能をアプリケーションへ組み込むためのオープンソースSDK。READMEではJavaScript/TypeScriptとGoをproduction-ready、PythonをBeta、DartをPreviewとしている。

## 依存関係

- 選択した言語用のGenkit SDK、モデルプロバイダーのパッケージ、Genkit CLIを使う。モデルプロバイダーによりAPIキーなどの認証情報が必要で、Vertex AIなど別の認証方式を使う場合もある。

## 実行条件

- 選択した言語をサポートする環境で実行する。READMEはNode.jsを含む具体的なバージョン要件を示していない。モデルの利用にはプロバイダーごとの認証設定が必要。

対応言語: SDKの言語はJavaScript/TypeScript（Production-ready、全機能対応）、Go（Production-ready、全機能対応）、Python（Beta、幅広い機能対応）、Dart（Preview、コア機能）。これは実装SDKの言語であり、生成・入出力機能が扱える自然言語の一覧ではない。自然言語の対応範囲はREADMEから確認できない。（出典: https://github.com/genkit-ai/genkit）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 利用する言語のSDKとモデルプロバイダーを選び、プロバイダーパッケージとGenkit CLIをインストールする。プロバイダーの認証を設定してGenkitを初期化し、SDKで生成やフローを実装する。CLIの `genkit start -- <command>` でアプリを起動し、Developer UIで実行・検証する。

## 変更履歴

- 2026-12-04: 初回登録
