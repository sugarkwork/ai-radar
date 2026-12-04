---
name: "Hex"
genre: "other"
url: "https://github.com/anomalyco/hex"
repo: "anomalyco/hex"
flags: ["unverified"]
risk_notes: "日本語を含む対応言語は音声認識モデルごとに異なります。READMEではSenseVoice Smallが日本語に対応すると記載されていますが、各モデルの対応条件や実機での動作は確認していません。"
stars: 9518
forks: 672
open_issues: 489
size_kb: 735650
language: "Rust"
created: "2026-07-17"
updated: "2026-12-03"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/ganfanren_ai/status/2120528948476174646"]
fetched_at: "2026-12-03T13:16:40.340249+00:00"
---

# Hex

## 出来ること

- 音声を端末上で文字起こしし、カーソル位置へ貼り付けるデスクトップアプリです。音声認識モデルの選択、アプリやサイトごとに設定できる文字列置換・整形などの出力処理、7日間を既定とする履歴、会議録音と文字起こし、CLI、録音済み会議を扱う読み取り専用のローカルMCPサーバーを備えるとREADMEに記載されています。モデルの初回ダウンロード後は端末上で文字起こしし、音声やテキストを外部へ送信しないとの説明もあります。

## 目的・背景

- 音声入力を、現在使っているアプリに直接貼り付ける用途のツールです。READMEでは、キーを押して話し、離すと文字起こし結果を入力する基本操作を説明しています。

## 依存関係

- 初回起動時に音声認識モデルをダウンロードするとREADMEに記載されています。モデルを自分で追加する場合はGGUF形式に対応すると説明されています。その他の依存関係はREADMEから確認できません。

## 実行条件

- macOS（Apple silicon）、Windows x64・ARM64、Linux x86_64・ARM64向けの配布形態がREADMEに掲載されています。対応する音声認識モデルは設定画面から選択できます。会議録音はmacOS・Windows・Linux対応で既定ではオフです。

対応言語: 音声認識はモデル別。READMEでは、Parakeet v3は欧州25言語、Cohere Transcribeは14言語、Whisper large-v3-turboはほぼすべての言語、Qwen3-ASR 0.6Bは中国語と他29言語、SenseVoice Smallは中国語・日本語・韓国語・英語、Nemotron 3.5 ASRは27言語、Granite Speech 5.0は7言語に対応すると説明されています。モデルごとの条件や各言語での性能は独立確認していません。（出典: https://github.com/anomalyco/hex）
日本語対応: 音声認識ではSenseVoice Smallが日本語対応とREADMEに記載されています。他モデルの日本語対応や性能はこの資料だけでは確認できません。（出典: https://github.com/anomalyco/hex）

## 最短手順

- README記載の配布方法から対象OS向けの安定版を入手して起動し、初回の音声モデルダウンロード後、ショートカットを押しながら話して離します。通常は音声認識結果が現在のアプリのカーソル位置に貼り付けられます。Homebrew、AUR、Linux向けインストールスクリプト、Nixでの導入方法もREADMEに記載されています。

## 変更履歴

- 2026-12-04: 初回登録
