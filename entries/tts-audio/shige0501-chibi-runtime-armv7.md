---
name: "chibi-runtime-armv7"
genre: "tts-audio"
url: "https://github.com/shige0501/chibi-runtime-armv7"
repo: "shige0501/chibi-runtime-armv7"
license: "Apache-2.0"
stars: 0
language: "C"
created: "2026-12-25"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 36
archived: false
flags: ["unverified"]
risk_notes: "READMEではIS01での試行とCインターフェースのMacでの試行のみとされています。NEON非対応CPUではクラッシュする可能性があり、近年のAndroidでは古い対象SDKのアプリをインストールできない場合や、Android 10以降でアプリのfilesフォルダーからプログラムを実行できない場合があります。音声モデルと辞書は同梱されず、各配布元のライセンス確認が必要です。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/FumiShingai/status/2136947060436091104"]
fetched_at: "2026-12-27T00:26:47.879367+00:00"
---

# chibi-runtime-armv7

## 出来ること

- 日本語テキストから24 kHz音声を生成するchibi-ttsと読み推定のchibi-yomiを、32ビットARMv7+NEON向けに動かす非公式移植です。README記載の構成はRustライブラリ、Cインターフェース、コマンドラインツール、Android用Javaラッパーとサンプルアプリです。

## 目的・背景

- 作者は、NEON intrinsicsと一部アセンブリによるカーネル、重みのタイル化、int4重みの再利用で処理を高速化したと説明しています。READMEのIS01での測定では「テストが2つ失敗しました。」（音声長2.2秒）の生成速度は、通常のRust実装が0.28倍リアルタイム、移植カーネル使用時が2.04倍リアルタイムです。最適化後の値は3回の中央値、最適化前は1回の測定で、他アプリが動作中だと速度は約半分になるとの記載です。これはREADMEに記された作者の測定報告で、独立した検証ではありません。

## 依存関係

- Rust 1.88以降とAndroid NDK r23〜r28が必要です。ビルドスクリプトはパッチ対象コミットのchibi-runtimeを取得します。AndroidサンプルのビルドにはJDK 17とAndroid build-tools 34が必要です。chibi-tts/chibi-yomiのGGUFモデルとwords.tsvはリポジトリに含まれず、作者のHugging Faceリポジトリから別途用意します。モデルのライセンスはそれぞれ確認が必要です。

## 実行条件

- Android 1.6以降を対象とする手順がREADMEにあります。armv7-unknown-linux-musleabi向けRustターゲットを追加し、Android NDKを指定してbuild.shを実行する例が掲載されています。Androidアプリではモデルを非圧縮でassetsに置く必要があり、Android 10以降ではアプリのfilesフォルダーからのプログラム実行ができない場合があります。また、NEON非対応CPUではクラッシュします。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Rustターゲットを追加し、Android NDKを指定して `sh build.sh` を実行します。生成された `chibi-say` を端末へ転送し、モデルのあるフォルダーと音声 `mio` を指定して、標準入力から日本語テキストを渡します。READMEの例は `echo 'こんにちは。' | ./chibi-say <folder> mio > out.bin` です。出力はPCMそのものではなく、文ごとのサンプル数（リトルエンディアン4バイト）とサンプル列で構成されます。

## 変更履歴

- 2026-12-27: 初回登録
