---
name: "ComfyUI 長尺動画AnimeSharpアップスケーラー"
genre: "video-gen"
url: "https://github.com/FURUYAN1234/comfyui-long-video-upscaler"
repo: "FURUYAN1234/comfyui-long-video-upscaler"
license: "GPL-3.0"
stars: 1
language: "Python"
created: "2026-09-13"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 13
size_kb: 3194
archived: false
flags: ["unverified"]
risk_notes: "README記載のメモリ値は作者による開発時の測定例で、他環境での再現性は確認されていません。付属コード・ワークフローはGPL-3.0ですが、使用モデル4x-AnimeSharpはCC BY-NC-SA 4.0で、商用制作にはモデル側の条件確認が必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/FURUYAN123456/status/2132267674663281104"]
fetched_at: "2026-12-27T00:32:05.002051+00:00"
---

# ComfyUI 長尺動画AnimeSharpアップスケーラー

## 出来ること

- 完成済み動画を1フレームずつアップスケールし、元の音声を維持してMP4として保存するComfyUIワークフローと専用カスタムノード。READMEではMiniMax H3の完成動画を含む一般的な動画ファイル向けと説明されています。

## 目的・背景

- 作者は、動画全体を画像バッチに展開する方式で開発時の28秒・672フレーム動画を処理した際、Pythonプロセスが約80GBまで増加し、WSLがOOMで停止したため、フレーム単位で処理する構成にしたと説明しています。

## 依存関係

- READMEはComfyUIワークフローとして案内し、モデル選択ノードで4x-AnimeSharp.pthを選んでアップスケールノードへ接続する手順を記載しています。モデルはKim2091のCC BY-NC-SA 4.0と説明されています。

## 実行条件

- 完成済みMP4またはComfyUIが対応する動画を入力する後処理用です。MiniMax H3の生成グラフへ通常は途中挿入しない、とREADMEに記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 配布ZIPを展開します。
2. READMEの導入手順と必要モデル・環境を確認します。
3. ワークフローを開き、モデル選択ノードで4x-AnimeSharp.pthを選びます。
4. そのモデル出力をLongVideoUpscaleSafeノードのアップスケールモデル入力へ接続し、完成動画を入力して実行します。

## 変更履歴

- 2026-12-27: 初回登録
