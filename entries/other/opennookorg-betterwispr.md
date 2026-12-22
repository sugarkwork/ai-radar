---
name: "BetterWispr"
genre: "other"
url: "https://github.com/opennookorg/betterwispr"
repo: "opennookorg/betterwispr"
license: "Apache-2.0"
stars: 574
language: "Swift"
created: "2026-10-07"
updated: "2026-12-21"
forks: 70
open_issues: 23
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 100
size_kb: 5807
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・依存関係。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135035045324980473"]
fetched_at: "2026-12-22T06:05:03.074161+00:00"
---

# BetterWispr

## 出来ること

- 公式READMEによると、macOS上でショートカットを押しながら話し、離すと入力中のアプリに文字を貼り付ける音声入力ツール。Whisper、NVIDIA Parakeet、Cohere Transcribe、Apple speechに対応すると記載されている。口述した英語文をClaude Code、Codex、API接続またはOllamaでメール・Slackメッセージ・AIプロンプト向けに整形する機能、語彙登録と訂正、ボットを使わない会議メモ、ファイルやリンクの文字起こしも説明されている。これらはREADME上の機能説明であり、独立した動作検証ではない。

## 目的・背景

- macOS向けの無料・オープンソース音声入力ツールとして公開されている。READMEは、音声認識がMac上で実行され、API接続またはCodexサブスクリプション文字起こしを選んだ場合に限り音声が端末外へ送られると説明している。匿名利用統計は初期状態で有効で、設定から無効化できる。README記載の統計項目やデータ保存条件を確認して利用判断すること。

## 依存関係

- 公式READMEに記載されたモデル選択肢はWhisper、NVIDIA Parakeet、Cohere Transcribe、Apple speech。API接続を使う場合は選択したプロバイダーへ音声が送信される。設定・語彙・履歴は `~/Library/Application Support/BetterWispr/` に保存され、APIキーはmacOS Keychainに保存されるとREADMEにある。個別モデルの配布条件や追加の依存関係はREADME本文からは確認できない。

## 実行条件

- macOS 14以降が必要で、Apple Siliconが推奨される。Cohere TranscribeはmacOS 15以降と記載。マイクとアクセシビリティの許可が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: Parakeetは日本語対応と明記。Whisperは約100言語とあるが、日本語を個別に明記していない。Cohere TranscribeおよびApple speechの日本語対応はREADME本文から確認できない。（出典: https://github.com/opennookorg/betterwispr）

## 最短手順

- 1. 公式READMEのReleasesリンクからDMGを取得し、BetterWisprをApplicationsへドラッグする。
2. アプリを開き、初回案内に従ってModelsでモデルを選ぶ。
3. マイクとアクセシビリティへのアクセスを許可する。
4. 任意の入力欄を選び、⌥ Spaceを押しながら話し、離す。貼り付けが安全にできない場合はクリップボードへコピーされるとREADMEに記載されている。

READMEには、更新後に貼り付けが動かない場合、システム設定のプライバシーとセキュリティにあるアクセシビリティ一覧からBetterWisprを削除して再追加する手順もある。

## 変更履歴

- 2026-12-22: 初回登録
