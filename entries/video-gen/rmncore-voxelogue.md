---
name: "Voxelogue"
genre: "video-gen"
url: "https://github.com/rmncore/Voxelogue"
repo: "rmncore/Voxelogue"
license: "MIT"
stars: 2
language: "JavaScript"
created: "2026-11-28"
updated: "2026-12-14"
forks: 0
open_issues: 2
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 31331
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/cutetoxicguy/status/2133102326311481549"]
fetched_at: "2026-12-26T04:45:28.932135+00:00"
---

# Voxelogue

## 出来ること

- 会話台本をもとに、キャラクター、カメラカット、音声、字幕、効果音を含む縦型ボクセル動画を生成するパイプラインです。READMEは、コーディングエージェントがショットを計画し、音声を生成して、フレームを確認し、`renders/<name>.mp4` に保存すると説明しています。例として3本の動画へのリンクがあります。

## 目的・背景

- READMEでは、ボクセルと会話を組み合わせたリール制作パイプラインとして説明されています。

## 依存関係

- READMEに記載されたツールはPython、Node.js、Google Chrome、FFmpegです。プロジェクト依存関係は `npm ci` で導入します。音声にはElevenLabs APIキーを利用できます。Windowsではキーなしでも組み込み音声を使えますが、音楽と効果音は省略されます。macOSでは音声利用にAPIキーが必要で、キーなしの場合は `--silent` で無音動画をレンダリングできます。

## 実行条件

- README記載のセットアップ対象はWindowsとmacOSです。コーディングエージェントにフォルダーを開かせ、台本を渡して生成を依頼する方法と、`pipeline.py` を使ってビルド、プレビュー、チェック、レンダリングを行う方法があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Python、Node.js、Google Chrome、FFmpegを用意します（READMEのWindows手順ではwinget、macOSではHomebrewを使用）。
2. リポジトリのフォルダーで `npm ci` を実行します。
3. 必要に応じて `ELEVENLABS_API_KEY_2` を設定します。Windowsではキーなしでも組み込み音声で動作し、macOSでは音声利用にキーが必要です。
4. コーディングエージェントでフォルダーを開き、台本と「Make a voxel reel from this script using this folder.」を渡します。単独実行する場合は `python pipeline.py build examples/episodes/night-desk.json` などを使います。

## 変更履歴

- 2026-12-26: 初回登録
