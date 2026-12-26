---
name: "AI Voice Comic Maker"
genre: "video-gen"
url: "https://github.com/FURUYAN1234/ai-voice-comic-maker"
repo: "FURUYAN1234/ai-voice-comic-maker"
license: "MIT"
stars: 3
language: "JavaScript"
created: "2026-05-15"
updated: "2026-12-25"
forks: 2
open_issues: 1
commits_30d: 21
commit_cadence: "daily"
commits_90d: 54
size_kb: 275951
archived: false
flags: ["unverified"]
risk_notes: "投稿文は12本のアプリ・プラグインを含むエコシステムとFURU Voice Lensを紹介していますが、このリポジトリのREADMEが説明する対象はAI Voice Comic Makerです。Voice Lensの機能、OpenAIへの音声送信条件、掲載された別アプリやワークフローは、このREADMEだけでは確認できません。投稿文中のそれらの説明を本リポジトリの機能として扱わないでください。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:29:14.031061+00:00"
---

# AI Voice Comic Maker

## 出来ること

- 4コマ漫画画像1枚から、台詞を読み上げる縦型ショート動画を作成する。READMEは日本語または英語の判定と、漫画の言語およびTTS設定に応じた音声合成経路を説明している。

## 目的・背景

- 漫画画像から音声付き動画を作り、TikTokやYouTube Shortsなど向けの動画素材として利用するアプリ。READMEではSuper FURU AI 4-koma Systemなどが生成する形式への対応も述べている。

## 依存関係

- ローカルNode.jsバックエンド、Remotionによるサーバー側動画レンダリング、ヘッドレスChromiumが必要。日本語TTSエンジンとして、localhost:50021のVOICEVOXまたはlocalhost:7789のSupertonic 3の少なくとも一方が必要。API機能にはインターネット接続と選択した事業者のAPIキーが必要で、API料金は別途。

## 実行条件

- READMEはWindows用ZIPを展開し、start_ai-voice-comic-maker.batを起動する方法を案内している。初回起動時にNode.js、MCP、MP4レンダリング用ブラウザー、VOICEVOX Engine、Supertonic 3を必要に応じて準備すると記載。Webデモとしては動作せず、GitHub Pagesは案内ページ。画像入力はPNG/JPEG/WebPで1枚、20 MiB以下。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のWindows手順: リポジトリのZIP全体をダウンロードして展開し、start_ai-voice-comic-maker.batをダブルクリックする。AI API機能を使う場合はインターネット接続と利用する事業者のAPIキーを用意する。

## 変更履歴

- 2026-12-26: 初回登録
