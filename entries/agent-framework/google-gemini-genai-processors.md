---
name: "GenAI Processors Library"
genre: "agent-framework"
url: "https://github.com/google-gemini/genai-processors"
repo: "google-gemini/genai-processors"
license: "Apache-2.0"
stars: 2145
language: "Python"
created: "2025-04-29"
updated: "2026-12-07"
forks: 236
open_issues: 27
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 3
size_kb: 2869
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/RealMarvelX/status/2131981111077019740"]
fetched_at: "2026-12-27T06:15:51.882458+00:00"
---

# GenAI Processors Library

## 出来ること

- Pythonでテキスト、画像、音声、JSONなどを扱うProcessorを組み合わせ、生成AI向けの非同期・並列処理やストリーミングを構成できる。READMEにはGeminiのターン単位API呼び出し向けGenaiModel、リアルタイム対話向けLiveProcessor、独自Processorの作成例がある。

## 目的・背景

- READMEは、モデルやエージェント、ツール間で入力・出力の表現をそろえるContent Model、asyncioでコンテンツストリームを変換するProcessor、標準の非同期ストリーミングを主要な設計要素として挙げている。

## 依存関係

- READMEに記載された実装基盤はPythonのasyncio。追加の依存パッケージの全容はREADME本文だけでは確認できない。

## 実行条件

- Python 3.10以降。インストール例は `pip install genai-processors`。Gemini APIを使う場合の認証情報や各APIの利用条件はREADME本文に記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は `pip install genai-processors`。概念と実装例は公式ドキュメントサイトおよびREADME掲載のColabを参照する。

## 変更履歴

- 2026-12-27: 初回登録
