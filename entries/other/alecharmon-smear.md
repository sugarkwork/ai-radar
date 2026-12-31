---
name: "smear"
genre: "other"
url: "https://github.com/alecharmon/smear"
repo: "alecharmon/smear"
license: "MIT"
stars: 215
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 6
open_issues: 54
commits_30d: 21
commit_cadence: "daily"
commits_90d: 21
size_kb: 9142
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明と例に基づく登録で、実機での動作や再現性は未確認。Linux Homebrew版はx86-64、AVX2、glibc 2.34以降、macOS版はApple silicon、macOS 15以降が条件。FFmpegへのフォールバックには別途FFmpegのインストールが必要。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/TiagerBao/status/2138416338054054310"]
fetched_at: "2026-12-31T03:07:52.721911+00:00"
---

# smear

## 出来ること

- smearはBlood製のLinux/macOS向けメディアCLI。FFmpeg互換の引数で動画のトリミング、コンテナ変更、音声抽出、サムネイル作成、エンコードを行う。smearがコマンド全体を処理できない場合は、元の引数をインストール済みFFmpegへ渡す。smear-probeはffprobe互換CLIで、ストリーム、チャプター、メタデータ、パケットの確認に対応するとREADMEに記載。

## 目的・背景

- 既存のFFmpegコマンド形式を使ってメディア処理を行い、smearで扱えないコマンドはFFmpegにフォールバックするツールとしてREADMEで紹介されている。

## 依存関係

- Homebrew導入後もFFmpegは別途インストールが必要で、フォールバックに使う。LinuxのHTTPS helperはOpenSSL 3を使用。ソースビルドにはBlood 0.0.25が必要。

## 実行条件

- Homebrew版はApple silicon搭載macOS 15以降、またはAVX2対応Linux x86-64・glibc 2.34以降。READMEにはLinuxでのアーカイブ導入手順とソースビルド手順も記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例: `smear -ss 10 -i input.mp4 -t 10 -c copy clip.mp4` で再エンコードせず10秒を切り出す。音声抽出例は `smear -i input.mp4 -vn -c:a copy audio.m4a`。結果確認には `smear-probe -show_streams -of json clip.mp4` を使う。Homebrewでは `brew tap alecharmon/smear https://github.com/alecharmon/smear.git` の後に `brew install alecharmon/smear/smear`。

## 変更履歴

- 2026-12-31: 初回登録
