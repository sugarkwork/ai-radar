---
name: "Google AI Ultraプランを対象のコーディングエージェントで使う方法"
genre: "coding-agent"
url: "https://aistudio.google.com/docs/google-ai-plan-in-other-apps"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "ガイドの記載はGoogleによる説明で、独立した実機検証ではない。利用可能なアプリ、モデル、クォータ、対象プラン、試用期間は変更される可能性がある。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/xiangxiang103/status/2130829575886356765"]
fetched_at: "2026-12-28T07:46:28.566224+00:00"
---

# Google AI Ultraプランを対象のコーディングエージェントで使う方法

## テーマ

- Google AI Ultraの個人プランを、公式に対象とされた7つのサードパーティ製コーディングエージェントで利用するための公式ガイド。固定30日間の試験提供は2027年1月9日までとされている。

## 著者の主張

- Googleのガイドによると、対象アプリのモデルプロバイダー設定で「Google AI Ultra plan」を選び、Ultra契約に紐づく個人Googleアカウント（@gmail.com）で接続する。対象はAmp、fx、Hermes Agent、omp、OpenClaw、OpenCode、Pi。接続後はGemini Helium、Neon、Carbon、Hydrogen、Gemini 3.5 Flash-Liteを選べる。対象アプリとモデルは共通の追加月間クォータを使い、Geminiアプリ、Google AI Studio、Google Antigravityの既存利用枠には影響しないと説明されている。

## 裏取り・注意点

- 公式ガイドで手順、対象アプリ・プラン、共有クォータ、モデル、認可範囲、未対応機能を確認。接続には個人Ultra契約が必要で、家族プランでは支払い担当者が対象。共有メンバー、Pro/Plus、Workspace、Education、Business向けUltraは対象外。認可は推論リクエスト用で、GmailやDrive等へのアクセス権は付与しないとされる一方、基本アカウントプロフィールはアプリに共有される。Google Search grounding、サーバー側Deep Research、File Search、画像生成、TTSはこの接続経由では利用できず、Gemini APIキーが必要。保存資格情報は接続したマシンに結び付けられ、7日ごとの再接続が必要との記載もある。これらはGoogleの説明であり、独立した実機検証はしていない。

対応言語: 利用者向けの自然言語対応範囲は公式ガイドに明記なし。各モデル・アプリの別設定に依存する可能性があり、この資料からは特定できない。（出典: https://aistudio.google.com/docs/google-ai-plan-in-other-apps）
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google AI Studio公式ガイド: https://aistudio.google.com/docs/google-ai-plan-in-other-apps
Google公式告知（公開日 2026-12-09）: https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/

## 変更履歴

- 2026-12-28: 初回登録
