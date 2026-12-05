---
name: "YUZU Creator Studio"
genre: "video-gen"
url: "https://github.com/animede/h3-creator-studio"
repo: "animede/h3-creator-studio"
license: "Apache-2.0"
stars: 6
language: "Python"
created: "2026-11-22"
updated: "2026-11-26"
forks: 2
open_issues: 0
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 33281
archived: false
flags: ["unverified"]
risk_notes: "VRAM 6GBからの動作や生成速度などの性能記述はREADME上の作者説明。独立した実測としては確認していない。生成機能で利用できる自然言語と、日本語入力・出力の対応範囲はREADMEから確認できない。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/uzuki425/status/2125956651383746582"]
fetched_at: "2026-11-26T17:19:45.393243+00:00"
---

# YUZU Creator Studio

> 出典の確認日時: 2026-11-26 17:18 UTC ～ 2026-11-26 17:19 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEによると、画像生成・参照画像を使った編集、音声付き動画生成、音楽生成、読み上げ、画像と曲からのMV作成、物語文などからの短編動画作成、動画・画像・音楽の簡易編集ができます。ギャラリー、プリセット、プロンプト強化・作詞・物語づくりの機能も記載されています。これらはREADME上の説明であり、独立した動作確認ではありません。

## 目的・背景

- READMEでは、複数の制作工程をブラウザ画面のタブにまとめ、ノード接続なしで素材を使い回せるスタジオとして説明されています。画像・動画・音楽・MV・短編動画・編集の6タブを備え、処理はローカルで行い外部へ送信しないと作者は述べています。

## 依存関係

- READMEに記載された構成エンジンはMiniMax-H3（動画）、MiniMax-H3-Image（画像）、ACE-Step（音楽）、AivisSpeech（読み上げ）。MV用の音声処理にはDemucsとlibrosa、編集にはffmpegを使うと説明されています。setupでは各エンジン、環境、モデルを用意します。

## 実行条件

- README記載の対応環境はWindows 10/11またはDebian/Ubuntu系Linux（x64）とNVIDIA GPU。CUDA 13対応ドライバ（580以降）が必要とされています。RAMは32GB以上を前提とし、16GBでも動画を作れる経路があるとの説明です。ストレージは約175GBの空き容量を推奨。性能・要件の記述は作者の説明です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- WindowsではGit、Python 3.12、ffmpegを用意してから、README記載のPowerShell手順でリポジトリをcloneし、`setup.bat`を実行します。LinuxではGit、ffmpeg、curlを用意してclone後に`./setup.sh`を実行します。初回はモデル取得に数時間かかる場合があるとREADMEにあります。

## 変更履歴

- 2026-12-05: 初回登録
