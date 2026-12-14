---
name: "Meetily"
genre: "other"
url: "https://github.com/Zackriya-Solutions/meetily"
repo: "Zackriya-Solutions/meetily"
license: "MIT"
stars: 33488
language: "Rust"
created: "2024-12-26"
updated: "2026-12-08"
forks: 3742
open_issues: 446
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 79
size_kb: 47284
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/JackyPengcnm/status/2132372174451163232"]
fetched_at: "2026-12-14T07:47:09.027514+00:00"
---

# Meetily

## 出来ること

- 会議をリアルタイムで文字起こしし、AIで要約を作成する会議アシスタント。READMEによると、文字起こしにはWhisperまたはParakeetを使え、要約には既定でローカルモデルを使う。Claude、Groq、OpenRouter、OpenAI互換エンドポイントも選択できる。クラウドAIを選んだ場合、READMEでは送信対象を文字起こしテキストとしている。

## 目的・背景

- READMEは、会議情報を自分の環境で処理・管理したい利用者向けのプライバシー重視ツールとして説明している。ローカル処理やオープンソースモデルの利用を特徴として挙げている。

## 依存関係

- Windowsの配布インストーラーはVulkan対応Whisperビルドを使用し、AVX2対応のx64 CPUが必要。macOSの配布版はApple Silicon向け。READMEはLinuxではx86_64とglibc 2.35以降を要件としている。

## 実行条件

- Windowsはx64、macOSはApple Silicon向けの公式配布版がREADMEに記載されている。Linuxではソースからのビルド、またはx86_64・glibc 2.35以降向けのインストール方法がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windowsは公式GitHub Releasesから.exeインストーラーをダウンロードして実行する。macOSは.dmgを開き、MeetilyをApplicationsへドラッグしてから起動する。公式READMEは配布元をmeetily.aiまたは公式GitHub Releasesに限定するよう案内している。

## 変更履歴

- 2026-12-14: 初回登録
