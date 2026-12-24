---
name: "Meeting Me"
genre: "rag"
url: "https://github.com/Zonghang-FU/Meeting-Me"
repo: "Zonghang-FU/Meeting-Me"
license: "GPL-3.0"
stars: 106
language: "Swift"
created: "2026-12-07"
updated: "2026-12-23"
forks: 11
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 4165
archived: false
flags: ["unverified"]
risk_notes: "「near-human」等の翻訳品質や性能の表現はREADME上の作者の説明で、独立検証ではありません。画面共有保護はmacOSおよび会議アプリに依存し、READMEも全状況での不可視性を保証しないとしています。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/TheArthiAI/status/2133729273919799506"]
fetched_at: "2026-12-24T20:06:23.571168+00:00"
---

# Meeting Me

## 出来ること

- READMEによると、macOS上でリアルタイム文字起こし、翻訳、会議中のAI質問応答、ローカル文書や過去の会議を使うMicro-RAG、ウェブ検索を利用できる会議アシスタントです。文字起こし・翻訳・RAGにはローカルエンジンやオンラインサービスなど複数の選択肢があります。

## 目的・背景

- 会議の字幕を表示し、会話の文脈や任意のローカル知識ベースを参照して返答の下書きを作る用途として説明されています。アプリはSwift製のネイティブmacOSアプリで、READMEはローカル中心の構成やサブスクリプション不要を特徴として挙げています。

## 依存関係

- READMEにはSwift、SwiftUI、AppKit、Core Audio、SQLite FTS5、Accelerateを使用するとあります。機能によりApple Speech、MLX、Core ML、Ollama、Metal llama-server、ローカルモデル、またはオンラインAPIが必要です。モデル類はアプリ本体とは別に取得すると記載されています。

## 実行条件

- 対象はmacOSです。READMEではネイティブHy-MT3 1.8Bの動作条件をmacOS 15.0以降および26.0以降とし、Apple Offline TranslationとApple Speechの一部機能はmacOS 26.0以降としています。利用する文字起こし・翻訳・RAG方式によって必要なモデルや外部サービスが異なります。

対応言語: READMEはUIが11言語で、音声認識、翻訳、AI応答には個別の言語設定があると説明。Hy-MT3 1.8Bの翻訳は102言語対応と記載。各機能の対応言語は方式・モデルに依存。（出典: https://github.com/Zonghang-FU/Meeting-Me）
日本語対応: READMEには日本語版READMEへのリンクがあり、UIは11言語対応と記載されています。個別の音声認識・翻訳・AI応答における日本語対応範囲は選択する方式・モデルに依存し、README冒頭の記載だけでは特定できません。（出典: https://github.com/Zonghang-FU/Meeting-Me）

## 最短手順

- READMEの案内では、リリース版を入手し、Settingsで文字起こし・翻訳方式を選びます。ローカルモデルを使う方式では、設定画面からモデル等を取得します。翻訳言語、RAGの利用、APIキーなどは各機能の方式に応じて設定します。READMEには、Apple Foundation Modelsによる端末内翻訳はmacOS 26以降でSettings → Translateから選べるとあります。

## 変更履歴

- 2026-12-24: 初回登録
