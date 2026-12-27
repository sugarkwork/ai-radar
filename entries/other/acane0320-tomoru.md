---
name: "Tomoru"
genre: "other"
url: "https://github.com/ACAne0320/Tomoru"
repo: "ACAne0320/Tomoru"
license: "GPL-3.0"
stars: 724
language: "Go"
created: "2026-10-31"
updated: "2026-12-26"
forks: 42
open_issues: 13
commits_30d: 94
commit_cadence: "daily"
commits_90d: 100
size_kb: 48619
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は翻訳モデルをHy-MT2と記載しているが、対象リポジトリの公式READMEはHy-MT3と記載している。 投稿では翻訳モデルをHy-MT2としていますが、公式READMEはHy-MT3と記載しています。READMEの記載を採用しました。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/neuronxwhite/status/2124803295722299521"]
fetched_at: "2026-12-27T10:34:35.229220+00:00"
---

# Tomoru

## 出来ること

- PCで再生中の音声を認識し、画面上に二言語字幕を表示する。音声認識と翻訳はローカルまたは選択したクラウドサービスで実行できる。アプリ単位またはシステム全体の音声を字幕化でき、画面範囲を選択して無音のゲーム台詞や画面内テキストを翻訳する機能もREADMEに記載されている。

## 目的・背景

- 動画・配信・ゲーム・会議など、PCで再生される音声に字幕を付けて視聴する用途。シーン別の用語集で固有名詞や誤認識した原文を修正できるとREADMEは説明している。

## 依存関係

- READMEでは音声認識にSenseVoice、Qwen-ASR、Cohere Transcribe、macOSのApple音声認識を挙げ、翻訳にIndex-TranslateおよびHy-MT3を挙げている。利用するエンジンやクラウドサービスによって依存先が異なる。

## 実行条件

- macOS 26以降（Apple silicon）、Windows 10/11（x64またはarm64）。Linuxはx64でUbuntu 22.04以降、arm64でUbuntu 24.04以降（GNOMEまたはKDE）。READMEによるとmacOS版は未notarizedのため、初回起動時に許可が必要。

対応言語: READMEはUI言語として英語、簡体字中国語、繁体字中国語、日本語、韓国語を列挙。音声認識・翻訳の対応言語は利用するエンジンやサービスごとに異なる可能性があり、READMEからは特定できない。（出典: https://github.com/ACAne0320/Tomoru）
日本語対応: UIは日本語対応。音声認識・翻訳の日本語対応範囲はREADMEから確認できない。（出典: https://github.com/ACAne0320/Tomoru）

## 最短手順

- GitHub Releasesから対象OSのインストーラーを取得して導入する。READMEにはmacOS/Linux向けinstall.sh、Windows PowerShell向けinstall.ps1による導入手順も掲載されている。

## 変更履歴

- 2026-12-27: 初回登録
