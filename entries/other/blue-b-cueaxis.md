---
name: "Cueaxis"
genre: "other"
url: "https://github.com/Blue-B/Cueaxis"
repo: "Blue-B/Cueaxis"
license: "GPL-3.0"
stars: 890
language: "JavaScript"
created: "2025-08-11"
updated: "2026-12-25"
forks: 73
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 43930
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 元投稿はオフライン翻訳モデルをHy-MT2と記載しているが、添付READMEはHy-MT3と記載。元投稿の「100% local」という説明に対し、READMEはオンライン翻訳エンジンも利用できるとしており、すべての構成でローカル完結するとは確認できない。 元投稿のHy-MT2は添付READMEのHy-MT3と異なる。翻訳エンジンにはオンライン方式もあり、全処理がローカルで完結するとは限らない。対応言語一覧と日本語の入出力対応範囲は、添付READMEで確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/ruyi3699/status/2123726295146414239"]
fetched_at: "2026-12-25T19:07:23.613782+00:00"
---

# Cueaxis

## 出来ること

- 動画・音声の音声認識からSRT字幕を作成し、字幕の翻訳、編集、同期、書き出しができる。認識にはWhisperを使うほか、WindowsではCohere Transcribe 2も選択可能。翻訳はHy-MT3によるオフライン方式またはオンラインエンジンに対応する。出力形式はSRT、VTT、ASS、動画への焼き込み、切替可能な字幕トラック。埋め込み字幕の抽出や画面上の文字認識（OCR）は行わない。

## 目的・背景

- 動画・音声から字幕を新規作成するデスクトップアプリ。公式READMEは、字幕がない素材の音声を文字起こしし、必要に応じて翻訳・編集して書き出す用途を説明している。

## 依存関係

- Windows x64の利用者向けZIP版はPythonやCUDA Toolkitを必要としない。NVIDIA環境ではGPUパックを初回にダウンロードする。開発起動にはNode.js 22.12.0以上とnpm ciが記載され、依存関係の導入時にwhisper.cppを用意する。Linuxではcmake、build-essential、git、xz-utils、ffmpegが案内されている。

## 実行条件

- 利用者向けの案内はWindows x64 ZIP版。Linuxはソースからの実行またはAppImage/.debのビルドが案内されている。音声認識モデルやオフライン翻訳モデルは必要に応じてダウンロードする。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows x64 ZIPを取得して展開し、Cueaxis.exeを起動する。動画または音声を追加し、認識言語を指定またはAutoにして、Speechと必要なTranslationエンジンを選択する。「Create subtitles」を実行し、完了後にOutputの「Show in folder」からSRTを確認する。翻訳済みSRTだけが必要な場合は、既存SRTを追加して翻訳エンジンと言語を選ぶ。

## 変更履歴

- 2026-12-25: 初回登録
