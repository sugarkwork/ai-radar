---
name: "Handy"
genre: "tts-audio"
url: "https://github.com/cjpais/Handy"
repo: "cjpais/Handy"
license: "MIT"
stars: 43882
language: "Rust"
created: "2025-02-13"
updated: "2026-12-22"
forks: 4270
open_issues: 213
commits_30d: 20
commit_cadence: "daily"
commits_90d: 100
size_kb: 27659
archived: false
flags: ["unverified"]
risk_notes: "READMEではWhisperモデル（Small/Medium/Turbo/Large）とParakeet V3を挙げているが、対応言語の具体的な一覧はこの資料にないため不明。Windows向けwingetとmacOS向けHomebrew caskは開発者が保守していない旨が記載されている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/stretchcloud/status/2136417924990832821"]
fetched_at: "2026-12-26T00:34:01.309922+00:00"
---

# Handy

## 出来ること

- 音声をローカルで文字起こしし、結果を現在使っているアプリのテキスト欄へ貼り付けるデスクトップアプリ。READMEはSileroによるVADで無音をフィルタし、Whisperモデル（Small/Medium/Turbo/Large、利用可能な場合はGPUアクセラレーション）またはCPU向けのParakeet V3を選べると説明している。

## 目的・背景

- READMEによると、音声をクラウドへ送らずに文字起こしできる、オープンソースで拡張可能なツールを目指している。

## 依存関係

- READMEにはSilero VAD、WhisperまたはParakeet V3の利用が記載されている。詳細なビルド依存関係はBUILD.mdを参照するよう案内されている。

## 実行条件

- Windows、macOS、Linuxに対応。初回利用時はマイクとアクセシビリティのシステム権限が必要とREADMEに記載。READMEは音声処理がローカルで行われると説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式Releasesページまたは公式サイトから入手してインストールし、起動後に必要なマイク・アクセシビリティ権限を許可する。Settingsでキーボードショートカットを設定し、押している間またはトグル方式で録音、話した後に停止すると文字起こし結果が利用中のアプリへ貼り付けられる。Debian/Ubuntuでは依存関係を自動導入するため、ダウンロードした.debを `sudo apt install ./Handy_*.deb` でインストールするよう案内されている。

## 変更履歴

- 2026-12-26: 初回登録
