---
name: "AudioScript"
genre: "tts-audio"
url: "https://github.com/niyongsheng/AudioScript"
repo: "niyongsheng/AudioScript"
license: "MIT"
stars: 546
language: "Rust"
created: "2026-10-14"
updated: "2026-12-21"
forks: 87
open_issues: 3
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 100
size_kb: 2237
archived: false
flags: ["unverified"]
risk_notes: "投稿にあるMシリーズでの翻訳時間70〜77msとモデル約58MBはREADMEで確認できません。READMEは29以上の言語に対応と述べていますが、音声認識・翻訳それぞれの対応言語や組み合わせは特定できません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2124590237514879089"]
fetched_at: "2026-12-27T04:27:14.590437+00:00"
---

# AudioScript

## 出来ること

- システム音声、アプリ音声、マイク音声を取り込み、原文と翻訳の二言語字幕を表示します。会議モードでは音声をローカル録音し、オフラインで話者分離などの処理を行えます。録音や文字起こしはローカルに保存されるとREADMEに記載されています。

## 目的・背景

- ポッドキャスト、動画、会議などの音声を聞きながら、原文と翻訳を字幕で確認する用途向けです。

## 依存関係

- ビルド手順では pnpm install と pnpm fetch:mt を実行して依存関係とモデルを取得します。READMEには sherpa-onnx、Silero VAD、CTranslate2 などの利用が記載されています。

## 実行条件

- macOS 14.2以降（Apple Silicon）、Windows 10以降、またはUbuntu 24（x64）。x86-64 CPUはSSE4.1が必要です。Intel MKLアクセラレーションは設定で無効化でき、AVX2非対応CPUではポータブルバックエンドが自動選択されます。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 開発・ビルド手順は、`pnpm install`、`pnpm fetch:mt`、`pnpm tauri dev`（開発実行）または `pnpm tauri build`（パッケージ作成）です。

## 変更履歴

- 2026-12-27: 初回登録
