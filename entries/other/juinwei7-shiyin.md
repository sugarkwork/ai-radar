---
name: "拾音 Shiyin"
genre: "other"
url: "https://github.com/juinwei7/Shiyin"
repo: "juinwei7/Shiyin"
license: "AGPL-3.0"
stars: 244
language: "C#"
created: "2026-10-15"
updated: "2026-12-22"
forks: 34
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 141486
archived: false
flags: ["unverified"]
risk_notes: "投稿が述べるv6.3.2の公開日、Apple Developer ID署名・公証、Antigravity対応は、提供されたREADMEでは確認できません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2135031972288467021"]
fetched_at: "2026-12-22T06:05:41.008664+00:00"
---

# 拾音 Shiyin

## 出来ること

- 会議を録音し、ライブ文字起こしを表示します。停止後はMac上で録音を再文字起こしして話者を識別し、会議要約・決定事項・アクション項目・未解決の質問を作成できます。項目には録音内の該当時刻が付き、クリックして音声を確認できます。録音・文字起こし・話者識別はローカルで実行され、録音はアップロードされないとREADMEは説明しています。Markdown、PDF、Wordなどへの書き出しにも対応します。

## 目的・背景

- オンライン会議で第三者の録音Botを会議に参加させず、録音をSaaSサーバーへ送らずに会議記録を作る用途を想定したmacOSアプリです。録音の保管や処理の説明は公式READMEの記載に基づきます。

## 依存関係

- READMEによると、ローカル文字起こしにはwhisper.cppとBreeze ASR 25を使用し、設定でllama.cppとQwen3-ASR 1.7Bへ切り替えられます。日本語会議では初回文字起こし時にWhisper large-v3-turboをダウンロードすると記載されています。要約にはClaude Code、Codex CLI、各種API、OpenAI互換APIなどを選択できます。追加の依存条件はREADMEに記載がありません。

## 実行条件

- Apple Silicon搭載MacとmacOS 26が必要です。READMEはDMGをダウンロードして利用でき、Python、Homebrew、ffmpegのインストールは不要としています。

対応言語: Meetings can be in English, Chinese, Japanese, Cantonese, or Korean (experimental). Japanese meetings use Whisper large-v3-turbo. The README separately says the interface is available in English, Traditional Chinese, and Simplified Chinese.（出典: https://github.com/juinwei7/Shiyin）
日本語対応: 日本語会議の文字起こしに対応するとREADMEに記載。日本語会議ではWhisper large-v3-turboを初回文字起こし時にダウンロードして使用します。（出典: https://github.com/juinwei7/Shiyin）

## 最短手順

- 1. ツールバーのRecord（⌘R）を押します。オンライン会議では録音ソースを「Microphone + computer audio」に設定します。
2. 録音中は左側のライブ文字起こしを確認し、必要ならBookmark（⌘B）で重要な時点を記録します。
3. 録音を停止します。ライブ文字起こしから草稿が作られ、Mac上で録音を再文字起こしして話者を識別した後、正式な議事録に置き換わります。
4. 時刻付きの要約・決定事項・アクション項目などを確認します。項目の時刻をクリックすると録音の該当箇所を再生できます。
5. 必要に応じてMarkdown、PDF、Wordなどで書き出します。

## 変更履歴

- 2026-12-22: 初回登録
