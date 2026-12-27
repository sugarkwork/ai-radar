---
name: "Windows-Use"
genre: "agent-framework"
url: "https://github.com/Jeomon/Windows-Use"
repo: "Jeomon/Windows-Use"
license: "MIT"
stars: 766
language: "Python"
created: "2026-03-10"
updated: "2026-11-24"
forks: 101
open_issues: 13
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 24
size_kb: 1457
archived: false
flags: ["unverified"]
risk_notes: "READMEは「any LLM provider」としていますが、各プロバイダーのアカウント/APIキー要件や費用条件は、この資料だけでは確認できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ruyi3699/status/2131803772372562100"]
fetched_at: "2026-12-27T07:50:16.316086+00:00"
---

# Windows-Use

## 出来ること

- Windows UI Automation APIで画面上の情報を読み取り、LLMの判断に基づいてウィンドウ操作、クリック、文字入力、スクロール、ドラッグ、キーボードショートカットを行うとREADMEにあります。PowerShellコマンドの実行、Webページのアクセシビリティツリー経由の取得、ファイルの読み書き、仮想デスクトップ管理、音声入出力にも対応すると記載されています。投稿者はスクリーンショットに頼らずシステムのコントロール情報を読むと紹介しています。

## 目的・背景

- WindowsのGUIをAIエージェントから操作するためのプロジェクトです。READMEは、コンピュータービジョンモデルを必須とせず、Windows UI Automation APIから画面情報を読む方式を説明しています。

## 依存関係

- READMEにはPythonパッケージとしての導入方法と、Anthropic、OpenAI、Google Gemini、OllamaなどのLLMプロバイダー例があります。個別プロバイダーの追加依存関係や認証条件は、このREADME抜粋からは確認できません。

## 実行条件

- README記載の前提条件はPython 3.10以上、Windows 7/8/10/11です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python 3.10以上とWindows 7/8/10/11を用意します。2. `pip install windows-use`（または`uv add windows-use`）でインストールします。3. READMEのプロバイダー例にならってLLMを設定し、`Agent(...).invoke(task="...")`でタスクを実行します。

## 変更履歴

- 2026-12-27: 初回登録
