---
name: "ACE-Step UI"
genre: "tts-audio"
url: "https://github.com/fspecii/ace-step-ui"
repo: "fspecii/ace-step-ui"
license: "unknown"
stars: 5262
language: "JavaScript"
created: "2026-02-04"
updated: "2026-06-27"
forks: 808
open_issues: 62
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 20880
archived: false
flags: ["unverified"]
risk_notes: "READMEは「100% local」「無料」「商用利用に制限なし」などを主張していますが、利用条件や第三者モデルのライセンスを含め、ここでは独立確認していません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119803698633166913"]
fetched_at: "2026-11-25T10:21:27.880102+00:00"
---

# ACE-Step UI

> 出典の確認日時: 2026-11-25 10:20 UTC ～ 2026-11-25 10:21 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- ACE-Step 1.5と連携し、歌詞付きの楽曲やインストゥルメンタルの生成、BPM・キー・拍子・長さの調整、スタイルタグや複数候補の生成に対応するとREADMEに記載されています。音源を参照した生成、既存音源のカバーや一部区間の再生成、音声編集、ボーカル等のステム抽出、動画生成機能も紹介されています。

## 目的・背景

- READMEは、ローカルで動かすオープンソースの音楽生成モデルACE-Step 1.5向けに、生成・ライブラリ管理などを行うUIとして説明しています。ローカル動作、費用、商用利用に関する記載はREADMEの主張です。

## 依存関係

- README記載の構成は、フロントエンドがReact 18・TypeScript・TailwindCSS・Vite、バックエンドがExpress.js・SQLite（better-sqlite3）、音楽生成エンジンがACE-Step 1.5（Gradio API）です。音声関連ツールとしてAudioMass、Demucs、FFmpegを挙げています。

## 実行条件

- READMEではNode.js 18以上、Python 3.10以上（3.11推奨）またはWindows Portable Package、NVIDIA GPUのVRAM 4GB以上（LLM利用時は12GB以上を推奨）、音声処理用FFmpegを要件として記載しています。Windows Portable PackageではCUDA 12.8、標準インストールではuvを推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのクイックスタートでは、Windowsはリポジトリ内で `start-all.bat`、Linux/macOSは `./start-all.sh` を実行します。ACE-Step 1.5が既定の隣接ディレクトリにない場合、`ACESTEP_PATH` を設定します。手動起動ではACE-StepのGradio APIをポート8001で起動し、その後UIの `start.bat` または `./start.sh` を実行する手順です。

## 変更履歴

- 2026-12-05: 初回登録
