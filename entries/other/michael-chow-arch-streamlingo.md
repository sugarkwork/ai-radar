---
name: "StreamLingo"
genre: "other"
url: "https://github.com/michael-chow-arch/StreamLingo"
repo: "michael-chow-arch/StreamLingo"
license: "MIT"
stars: 38
language: "Python"
created: "2026-10-12"
updated: "2026-10-13"
forks: 2
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 1352
archived: false
flags: ["unverified"]
risk_notes: "Windows previewとして案内され、READMEではWindowsがテスト済み、LinuxとmacOSのインストールおよびライブキャプチャは未検証とされている。動作・翻訳精度は独立確認していない。自動言語判定はモデルと音声に依存し、短い音声、ノイズ、アクセント、混在言語で誤る場合がある。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2131213882626613520"]
fetched_at: "2026-12-27T21:24:17.125700+00:00"
---

# StreamLingo

## 出来ること

- YouTubeのライブ音声をブラウザータブから取得し、音声認識とOllamaによる翻訳を行って、プレイヤー内に字幕を表示する。配信者側の字幕は不要。READMEには英語→中国語、中国語→英語、自動判定→中国語、自動判定→英語の各モードが記載されている。

## 目的・背景

- 配信者の字幕がない場合でも、ライブ音声から翻訳字幕を生成する用途。READMEによると、同じ音声ベースの処理は通常のYouTube動画にも利用できる。

## 依存関係

- ローカルのOllamaとインストール済みテキストモデル、Python 3.11〜3.13を使用する。音声サービスにはNVIDIA GPU、CUDA 12 cuBLAS、CUDA 12向けcuDNN 9が必要。初回セットアップでは音声依存関係とWhisperモデルのダウンロードがあり、インターネット接続が必要。拡張機能のソースをビルドする場合はNode.js 22以上が必要。

## 実行条件

- Windows previewの手順ではChrome 116以上を使用。READMEではWindowsがテスト済みで、LinuxとmacOSのインストールおよびライブキャプチャは未検証とされる。CUDA 12.4.1 + cuDNN 9.3が検証済みの実行環境として記載されている。

対応言語: 翻訳方向は英語→中国語、中国語→英語、自動判定→中国語、自動判定→英語。自動判定はmultilingual Whisperモデルを使う。対応言語の範囲はREADMEに明記されたこれらのモードに限って確認できる。（出典: https://github.com/michael-chow-arch/StreamLingo）
日本語対応: 日本語の音声認識または翻訳対応はREADMEに記載がなく、対応を確認できない。（出典: https://github.com/michael-chow-arch/StreamLingo）

## 最短手順

- 1. Windows preview ZIPをダウンロードして展開する。2. Ollamaを起動し、Setup-StreamLingo.cmdを実行してモデル選択とPython環境・音声モデルの準備を行う。3. Start-StreamLingo.cmdを起動する。4. ChromeでDeveloper modeを有効にし、展開したdist/extensionをLoad unpackedで読み込む。5. YouTubeライブを開き、ポップアップから翻訳モードを選んで字幕を開始する。

## 変更履歴

- 2026-12-27: 初回登録
