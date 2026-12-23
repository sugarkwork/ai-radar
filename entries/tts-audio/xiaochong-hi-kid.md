---
name: "HiKid"
genre: "tts-audio"
url: "https://github.com/xiaochong/hi-kid"
repo: "xiaochong/hi-kid"
license: "MIT"
stars: 1247
language: "TypeScript"
created: "2026-04-19"
updated: "2026-04-24"
forks: 163
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 6864
archived: false
flags: ["unverified"]
risk_notes: "READMEの手順どおりに実機で動作するか、実用性や再現性は未確認。SoX、ASR/TTSサーバー、モデルファイルなどの詳細な導入手順はREADME本文に含まれず、INSTALL.mdの内容は今回確認できていない。READMEは商用利用・再販売・利益を得る利用を禁止すると記載している。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/fhwofjow51260/status/2122670106165829989"]
fetched_at: "2026-12-23T01:03:44.273123+00:00"
---

# HiKid

## 出来ること

- 子ども向けの英語スピーキング・リスニング練習用デスクトップアプリ。マイクに話しかけると英語で会話し、物語や言葉遊びを行うとREADMEに記載。音声認識、対話、音声合成をローカルパイプラインで処理し、オフラインで利用できるとの説明。

## 目的・背景

- 英語を母語としない国の子どもが、入力せずに英語の会話と聞き取りを練習するためのアプリとして紹介されている。

## 依存関係

- README記載の構成要素はSoX（録音・再生等）、kitten-tts-server（音声合成）、Qwen3-ASR-0.6Bを基盤とするasr-server（音声認識）、Ollama（既定モデルqwen3:0.6b）。Node.jsとnpmもセットアップに必要。各外部サービスやモデルの詳細な導入手順はINSTALL.mdを参照するよう案内されている。

## 実行条件

- README記載ではmacOS 12.0以降（Apple SiliconまたはIntel）、Node.js 20以降、npmが必要。WindowsとLinux版は計画中とされている。

対応言語: READMEはアプリでの会話・練習対象を英語として説明している。その他の自然言語が音声入力、認識、会話出力、合成に対応するかは不明。（出典: https://github.com/xiaochong/hi-kid）
日本語対応: READMEでは英語で会話すると説明されている。日本語の音声認識・会話・音声合成への対応は記載がなく不明。（出典: https://github.com/xiaochong/hi-kid）

## 最短手順

- READMEのQuick Start: `git clone https://github.com/xiaochong/hi-kid.git`、`cd hi-kid`、`npm install`。開発起動は`npm run dev`。音声サービスやモデルファイル等の導入詳細はINSTALL.mdを参照するよう記載されているが、その内容は今回確認できていない。

## 変更履歴

- 2026-12-23: 初回登録
