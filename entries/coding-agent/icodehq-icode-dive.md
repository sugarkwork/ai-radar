---
name: "iCode Dive"
genre: "coding-agent"
url: "https://github.com/icodehq/icode-dive"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿の対象版はv0.3.1だが、取得済みREADMEのバージョン表示はv0.5.13。READMEの機能説明をv0.3.1の仕様としては確定できない。 元投稿はv0.3.1、取得済みREADMEのバッジはv0.5.13。掲載内容はREADMEの記述に基づく。READMEではGemini Liveはアダプターのテスト対象で、ライブ検証済みとはされていない。クラウドAPIを利用するため完全オフラインではない。"
repo: "icodehq/icode-dive"
stars: 607
forks: 27
open_issues: 3
size_kb: 39135
language: "Go"
created: "2026-12-15"
updated: "2026-12-24"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/TiagerBao/status/2133477625079423276"]
fetched_at: "2026-12-25T05:43:32.211576+00:00"
---

# iCode Dive

## 出来ること

- 音声を文字起こしし、操作計画をポリシーで確認してデスクトップ操作やコーディングエージェントへの指示を実行する構成。Claude Code、Codex、Gemini CLI、Cursorなど12種への引き渡しをREADMEが説明している。操作にはdry-run、review、autoのポリシーがあり、ローカルのJSONLと画面フレームを記録する。再生は表示専用で操作を実行しないとされる。

## 目的・背景

- デスクトップ上の情報を参照して指示を作り、承認後にコーディングエージェントへ渡す作業を音声で扱う。READMEではOpenAI Skydiveの代替として紹介している。

## 依存関係

- GoのローカルsidecarとElectronのUIで構成。既定の音声モードはMiniMaxの計画モデル、音声認識、音声合成を使用する。任意のリアルタイムモードはQwen-Omni-RealtimeまたはGemini Liveを使用する。

## 実行条件

- Windows x64、macOS arm64／Intel x64、Linux x64の配布形式がREADMEに記載されている。既定モードではMiniMax APIキーとベースURLを設定する。必要に応じて画面収録とアクセシビリティの権限を許可する。署名のないビルドでは初回起動時に警告が出るとされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから対象OSのビルドを取得して起動する。初回設定で音声モードを選び、モデルの接続情報を入力する。Ctrl+Shift+Space（macOSは⌘+Shift+Space）で発話し、音声またはConfirm Pillで承認する。Consoleで操作記録と再生を確認できる。

## 変更履歴

- 2026-12-25: 初回登録
