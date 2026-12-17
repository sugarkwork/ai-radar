---
name: "Freefall"
genre: "coding-agent"
url: "https://github.com/walidboulanouar/freefall"
repo: "walidboulanouar/freefall"
license: "MIT"
stars: 19359
language: "Python"
created: "2026-12-15"
updated: "2026-12-16"
forks: 3466
open_issues: 1330
commits_30d: 50
commit_cadence: "daily"
commits_90d: 50
size_kb: 10356
archived: false
flags: ["unverified"]
risk_notes: "公開下書きとのREADME照合では、Freefallは画面と音声を扱うmacOS向けエージェントであり、投稿抜粋にある「Codiv」の無料トークンやGemini Live Duplex 1の告知とは別の対象。README記載の機能・手順は独立した実機検証をしていない。README上、Windows/Linuxはpreviewであり、Windows MSIは未署名。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/yttySs/status/2133353558309507459"]
fetched_at: "2026-12-17T02:56:16.839957+00:00"
---

# Freefall

## 出来ること

- macOS向けの音声・画面エージェント。画面の変化したフレームと音声をモデルに送り、自然言語の依頼からマウス・キーボード操作を行う。READMEではOpenAI、Anthropic、Gemini、OpenRouter、Ollama、LM Studio、vLLMなどのモデルやOpenAI互換サーバーに対応すると説明している。Dry-run、Background、Drive、Guideの入力モードがあり、Guideは操作せず説明・指示・描画を行う。音声入力には言語設定があり、例として日本語（ja）を含む。

## 目的・背景

- 作者は、会話中に画面上で操作を始める音声・画面エージェントとして説明している。README記載の特徴と主張であり、独立した実機評価ではない。

## 依存関係

- ソースからビルドする場合はCommand Line Tools（xcode-select --install）とPython 3.11以降またはuvが必要。アプリ導入後、選択したモデルによってはプロバイダーのAPIキーを設定する。Demoモードはキーとネットワーク不要。

## 実行条件

- macOS 14以降のApple siliconが対象。Intel Macは非対応。Windows MSIとLinux AppImageはpreviewとREADMEに記載されており、Windows MSIは未署名。

対応言語: 音声認識の入力言語設定としてes、fr、de、pt-BR、ar、hi、zh、ja、ko、ruなどを記載。これはSTT入力の設定例で、生成・会話全般の言語対応を保証する記載ではない。（出典: https://github.com/walidboulanouar/freefall）
日本語対応: 音声認識入力の言語設定に日本語（ja）が例示されている。コマンドは英語とREADMEに記載。その他の日本語入出力条件はREADME抜粋からは不明。（出典: https://github.com/walidboulanouar/freefall）

## 最短手順

- README記載のワンライン導入手順：`curl -fsSL https://walidboulanouar.github.io/freefall/install.sh | sh`。またはmacOS DMGを使う。ソースからは`git clone https://github.com/walidboulanouar/freefall && cd freefall`、`make app`、`open app/build/Freefall.app`。初回オンボーディングで権限とモデルを設定し、Dry-runで画面上の実行予定を確認する。キーなしで試す場合は、ターミナルで`make demo`または`freefall run --provider fake:demo --decider local --text hi`を実行する。

## 変更履歴

- 2026-12-17: 初回登録
