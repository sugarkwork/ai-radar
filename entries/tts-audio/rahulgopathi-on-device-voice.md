---
name: "on-device-voice"
genre: "tts-audio"
url: "https://github.com/RahulGopathi/on-device-voice"
flags: ["unverified"]
risk_notes: "日本語対応はREADMEで確認できない。投稿の「インターネットに接続せず」は実行時についての説明と読めるが、初回セットアップではモデルをダウンロードするためインターネット接続が必要。"
repo: "RahulGopathi/on-device-voice"
stars: 0
forks: 0
open_issues: 0
size_kb: 4983
language: "Swift"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
license: "Apache-2.0"
commits_30d: 2
commits_90d: 2
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/rS_alonewolf/status/2132308344098660652"]
fetched_at: "2026-12-26T20:38:50.508554+00:00"
---

# on-device-voice

## 出来ること

- READMEではAmphionLive-1.0 1.7Bを、話している間も聞き続け、相づちには会話を続け、割り込みがあると停止するfull-duplex音声モデルとして紹介している。iPhone Air（12 GB）で短時間の会話が動作したとの記載がある。これはREADMEの説明であり、独立した実測ではない。

## 目的・背景

- 音声入力から音声出力までをiPhone上で実行し、サーバーを使わない音声モデルのセットアップを提供する。

## 依存関係

- Mac、Xcode 26、XcodeGen、Hugging Face CLIが必要。iPhoneは十分なメモリ、Developer Mode、有線接続とロック解除が必要。アプリ署名のためXcodeへのApple IDサインインも必要。

## 実行条件

- README記載の実行環境はiPhone Air（12 GB）。実行時のネットワーク要否や、投稿にあるMLX 8bit量子化・メモリ消費量・Qwen3-TTSの構成は、添付READMEだけでは確認できない。モデルはセットアップ時にダウンロードされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 前提ツールを用意し、リポジトリのルートで `./run.sh amphionlive` を実行する。モデルをダウンロードし、アプリをビルド・インストールして、モデルをiPhoneへコピーしアプリを開く。

## 変更履歴

- 2026-12-26: 初回登録
