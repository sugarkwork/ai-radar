---
name: "WhisperSubTranslate"
genre: "tts-audio"
url: "https://github.com/Blue-B/WhisperSubTranslate"
repo: "Blue-B/WhisperSubTranslate"
license: "unknown"
stars: 853
language: "JavaScript"
created: "2025-08-11"
updated: "2026-11-18"
forks: 68
open_issues: 1
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 14146
archived: false
flags: ["unverified"]
risk_notes: "ライセンスはGitHub APIでunknown。Windows x64 ZIPは約2.15 GBで、音声認識・翻訳モデルは別途ダウンロードが必要。README記載の機能・条件は独立した実機検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/bkdgiffug/status/2119456913251258368"]
fetched_at: "2026-11-22T13:34:42.392232+00:00"
---

# WhisperSubTranslate

> 出典の確認日時: 2026-11-22 13:34 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- 動画内の音声からwhisper.cppで字幕を生成し、SRTとして出力する。埋め込み字幕トラックの抽出や画面内文字のOCRは行わない。翻訳は、モデルを初回ダウンロードした後にオフラインで使うHy-MT2、またはMyMemory、DeepL、OpenAI、Gemini、Claude、OpenAI互換プロバイダーに対応する。

## 目的・背景

- 動画音声の字幕化と字幕翻訳をローカルで扱うデスクトップアプリ。READMEでは、動画は端末から外部へ送られず、ローカル翻訳では字幕テキストも端末内に留まると説明している。

## 依存関係

- 音声認識にはwhisper.cpp、動画処理にはnpm経由のFFmpegを使用する。オフライン翻訳にはTencent Hy-MT2モデルが必要で、初回に別途ダウンロードする。オンライン翻訳エンジンの利用には、該当エンジンのAPIキーが必要な場合がある。

## 実行条件

- 配布版はWindows x64 ZIP。README記載の開発実行条件はNode.js 22.12.0以上で、`npm ci`後に`npm start`。Linuxではcmake、build-essential、git、ffmpegを導入してから`npm ci`し、CUDA利用時は事前にNVIDIA CUDA Toolkitを導入する。

対応言語: UIは英語、韓国語、日本語、中国語、ポーランド語のREADMEへの案内がある。音声認識の入力言語・翻訳の入出力言語の対応範囲は、提供されたREADME抜粋から確認できない。（出典: https://github.com/Blue-B/WhisperSubTranslate）
日本語対応: 日本語UIのREADMEがあるが、日本語の音声認識入力および翻訳入出力への対応は、このREADME抜粋から確認できない。（出典: https://github.com/Blue-B/WhisperSubTranslate）

## 最短手順

- Windows x64 ZIPを展開し、フォルダー内の`WhisperSubTranslate.exe`を起動する。短い動画を追加し、翻訳を「No translation」、音声言語を選択（またはAutomatic）、DeviceをAutomaticにしてStart Extractionを実行する。完了後、Open output folderからSRTを確認する。翻訳する場合はHy-MT2と対象言語を選び、必要なモデルを初回ダウンロードする。

## 変更履歴

- 2026-12-05: 初回登録
