---
name: "VoxNexus MT for Android"
genre: "other"
url: "https://github.com/VoxNexusAI/voxnexus-mt-android"
repo: "VoxNexusAI/voxnexus-mt-android"
license: "MIT"
stars: 8
language: "Kotlin"
created: "2026-11-25"
updated: "2026-12-14"
forks: 2
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 21
size_kb: 1866
archived: false
flags: ["unverified"]
risk_notes: "READMEではアプリをVersion 0.1.0のdemoと説明。翻訳モデルはAPKに含まれず、Hugging Faceでサインインしてライセンスに同意した上で別途取得する必要がある。READMEは投稿記載のTECNO POP 7での10.97 tokens/secおよび単一CPUスレッドの測定値を裏付けていない。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/crazyMLguy/status/2137058589378301969"]
fetched_at: "2026-12-27T23:40:02.510082+00:00"
---

# VoxNexus MT for Android

## 出来ること

- READMEによると、テキスト入力・貼り付けによるオフライン翻訳と、中国語または英語の音声入力に対応するAndroidアプリ。モデルの33言語・文字体系の任意の組み合わせ間を直接翻訳できると説明されている。入力したテキストや音声は端末外へ送信されないとREADMEに記載。

## 目的・背景

- 低スペックのAndroid端末上で、端末内に読み込んだモデルを使って翻訳するデモアプリ。アプリ自体にネットワーク権限はなく、翻訳モデルはAPKに含まれない。

## 依存関係

- Kotlin、Jetpack Compose、Gradle 9.9、Android Gradle Plugin 9.5を使用。ビルドにはJDK 17〜27、Android SDK command-line tools、README記載のSDK packages、CMake、NDKが必要。音声入力用にはVoxNexus-sherpa-mnnのprebuilt releaseを利用する。翻訳モデルと音声モデルは別途用意する。

## 実行条件

- arm64-v8a端末、Android 9（API 28）以降が必要。x86_64エミュレーターではエンジンを実行できないとREADMEに記載。モデル読み込み時のメモリは約700 MiB。モデルは346 MiBで、音声モデルは中国語用32.5 MiBまたは英語用26.9 MiB。UIは英語、簡体字中国語、繁体字中国語。音声認識入力は中国語（簡体字）と英語に対応。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは翻訳対象を33言語・文字体系と説明するが、添付README本文には対象言語の一覧がなく、日本語対応の有無を確認できない。音声認識入力として記載されるのは中国語（簡体字）と英語。（出典: https://github.com/VoxNexusAI/voxnexus-mt-android）

## 最短手順

- 1. GitHub ReleasesからモデルなしAPKを入手してインストールする。
2. READMEの案内に従い、Hugging Faceでサインインしてモデルページのライセンスに同意する。
3. `VoxNexus-MT-0.6B-Q4_0.gguf`をダウンロードする。
4. アプリで「Import model」を選び、ファイルを指定する。インポート後はダウンロード元ファイルを削除できるとREADMEに記載。

## 変更履歴

- 2026-12-27: 初回登録
