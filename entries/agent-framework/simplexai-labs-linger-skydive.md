---
name: "Linger-Skydive"
genre: "agent-framework"
url: "https://github.com/simplexai-labs/linger-skydive"
repo: "simplexai-labs/linger-skydive"
license: "MIT"
stars: 83
language: "TypeScript"
created: "2026-12-15"
updated: "2026-12-31"
forks: 7
open_issues: 6
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15157
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はLinger-Skydiveを「fully local」としているが、READMEはOpenAI、Anthropic、Gemini等のAPIモデルも対応対象に挙げている。また投稿の310.5ms medianを現行の一般的な性能値として読む場合、READMEではこれは旧v0.2のローカル4-bit・macOSサブセット評価に属し、OSWorld-G Full 564でのp50と説明されている。 投稿の「fully local」「Qwen4-35B-A3B (4-bit)」「310.5ms median」は、READMEの記載と範囲が異なる。READMEでは複数のクラウド/APIモデルにも対応し、310.5ms p50はOSWorld-G Full 564での旧v0.2ローカル4-bit・macOSサブセット結果として説明されている。READMEの現行v0.3.1表は別の評価条件を示す。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/crazyMLguy/status/2138840053640237311"]
fetched_at: "2027-01-01T13:15:16.332481+00:00"
---

# Linger-Skydive

## 出来ること

- READMEによると、画面を認識し、案内表示やカーソル・キーボード操作を行うSkydiveエンジンとネイティブコンパニオンを提供する。Drive、Guide、Background、Dry-runの操作モードがあり、人の入力による即時引き継ぎやEscキー2回での中断、パスワード欄のマスキングを備えると説明されている。音声機能はSenseVoiceとSilero VADを使うローカル経路のほか、xai-live、gpt-live、gemini-live、push-to-talkを記載。OpenAI Chat/Responses、Anthropic、Gemini、Codex CLI、ローカルOpenAI互換VLMにも対応するとしている。これらはREADME上の機能説明で、独立した実機検証結果ではない。

## 目的・背景

- 画面操作エージェントをmacOSおよびWindowsで利用できるようにし、エンジンを他のエージェント実行環境へ組み込めるようにするプロジェクト。READMEは、画面上の対象位置の認識、ネイティブ画面キャプチャ、アクセシビリティ情報の利用などを設計上の要点として挙げている。

## 依存関係

- READMEに記載された連携先・構成要素は、SenseVoice、Silero VAD、WebRTC AEC3、各種モデルAPI、Codex CLI、PolyStrata経由のローカルOpenAI互換VLM。個別の依存バージョンやインストール手順は、提示されたREADME範囲では確認できない。

## 実行条件

- READMEはネイティブコンパニオンの対象をmacOS 14以降およびWindows 11としている。本文ではmacOSのScreenCaptureKit、Windows 11のWindows Graphics Captureを使うと説明。投稿にあるApple M5 Pro、64GB RAM、Qwen4-35B-A3B 4-bitでの利用条件は、提供されたREADME範囲では明記を確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README冒頭の利用説明では、Linger Desktop内でmacOSは⌘⇧Space、WindowsはCtrl+Shift+Spaceを押してカプセルを呼び出す。スタンドアロンではOption+Spaceと記載されている。リポジトリ単体のセットアップ・ビルド手順は、提示されたREADME範囲では確認できない。

## 変更履歴

- 2027-01-01: 初回登録
