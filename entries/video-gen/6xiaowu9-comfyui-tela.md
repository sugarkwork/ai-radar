---
name: "ComfyUI Tela"
genre: "video-gen"
url: "https://github.com/6xiaowu9/ComfyUI-Tela"
flags: ["unverified"]
risk_notes: "元投稿の0.8.1の逐次耗時グラフとリアルタイム数値のゼロ表示修正は、添付READMEでは確認できない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
repo: "6xiaowu9/ComfyUI-Tela"
stars: 5
forks: 1
open_issues: 0
size_kb: 871
language: "Python"
created: "2026-12-08"
updated: "2026-12-21"
archived: false
license: "unknown"
commits_30d: 11
commits_90d: 11
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ahab_developer/status/2135271208329560497"]
fetched_at: "2026-12-22T13:20:40.282851+00:00"
---

# ComfyUI Tela

## 出来ること

- 作者のREADMEによると、MiniMax H3の動画・音声生成、ライブプレビュー、VRAM/RAM/ディスク推定と進捗表示、長尺動画の生成、音声差し替え、アップスケールに対応する。

## 目的・背景

- ComfyUIからTelaエンジンを操作し、生成条件や実行状況を確認するためのカスタムノード。

## 依存関係

- MiniMax H3とV3カスタムノード対応のComfyUI、Tela、NVIDIA CUDA、H3チェックポイント、テキストエンコーダー、動画・音声VAEが必要。MP4ストリーミング出力にはlibx264対応FFmpegとffprobe、音声にはAACが必要。

## 実行条件

- Windows x64またはLinux x86_64。既定のTelaは0.5.26。既存の安定版は>=0.5.5かつ<0.6.0でABI 5とデータ構造の検査を通る場合に利用可能。機能によって最低バージョンが異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodesに配置し、ComfyUIを再起動する。2. Tela Engine ManagerでRefresh Versionsを押し、互換版を選んでInstall & Switchを実行する。3. モデルを対応するComfyUIモデルディレクトリに配置し、Tela H3 Samplerで選択する。4. Tela Windowにプロンプトと長さを設定してWindowsに接続する。5. ImagesとAudioを24 fpsのCreate Videoに接続し、Save Videoにつなぐ。Render InfoをTela Render Infoに接続すると進捗を表示できる。

## 変更履歴

- 2026-12-22: 初回登録
