---
name: "Jiwa"
genre: "agent-framework"
url: "https://github.com/AryaBandhu/jiwa"
repo: "AryaBandhu/jiwa"
license: "MIT"
stars: 384
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-20"
forks: 52
open_issues: 22
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 8326
archived: false
flags: []
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
risk_notes: ""
sources: ["https://x.com/linfeng733/status/2134955834539114908"]
fetched_at: "2026-12-21T13:03:01.629676+00:00"
---

# Jiwa

## 出来ること

- READMEによると、音声でブラウザーを開く、スクロールする、画面上のボタンを指してクリックする、メモを入力する、ウィンドウを並べる、スクリーンショットを保存する操作が可能。Ctrl+Spaceで操作バーを切り替え、Escで現在のタスクを停止する。

## 目的・背景

- Windows PCやMacのデスクトップを音声で操作するためのツール。READMEは自動操作で誤クリックが起こり得ると説明している。送信や購入などを含む操作に注意し、必要なら Connections → Approvals で事前承認を設定する。

## 依存関係

- ソースからの起動には Node.js 22.13以上とGitが必要。READMEにはローカルコマンドはキー不要、Gemini、OpenRouter、OpenAIの接続方法も記載されている。OpenRouterでは画像とツールに対応したモデルを選ぶ。無料枠はモデルによって異なり、ライブ音声利用前に料金を確認する。

## 実行条件

- 配布対象はWindows 10/11 x64とApple silicon Mac。Windows版は署名なし、Mac版は公証なしと記載されている。音声や画面はセッション中に選択したAIプロバイダーへ送信されると作者は説明している。

対応言語: READMEは音声操作にHindi、English、Hinglishを挙げる。（出典: https://github.com/AryaBandhu/jiwa）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リリースからOSに合う配布物を取得して起動する。
2. Connections → Add API key → Choose model でモデルを設定する。ローカルコマンドはキー不要。
3. Windowsでは Voice → Audio input でマイクを選び、Test microphone で確認する。必要に応じて Enable “Hey Jiwa” を有効化する。
4. 「Open Chrome」などの操作を試す。
開発起動は `git clone https://github.com/AryaBandhu/jiwa.git`、`cd jiwa`、`npm ci`、`npm start` の順。

## 変更履歴

- 2026-12-22: 初回登録
