---
name: "Live Dub"
genre: "tts-audio"
url: "https://github.com/gouthamganeshm/live-dub"
flags: ["unverified"]
risk_notes: "READMEには非商用限定のモデルが2つ含まれると記載されている。Colabの無料GPUには利用枠の制限があり、利用できない場合がある。日本語への対応は確認できない。"
repo: "gouthamganeshm/live-dub"
stars: 3
forks: 2
open_issues: 0
size_kb: 9882
language: "JavaScript"
created: "2026-12-28"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 8
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/KOF97AI/status/2137868377918169152"]
fetched_at: "2026-12-29T13:42:26.608437+00:00"
---

# Live Dub

## 出来ること

- Chromeのタブで再生する動画の音声を処理し、元の音楽や効果音を残しながら音声を吹き替えることを目指す拡張機能。READMEによると再生は約1分遅れ、早口では音声が急いだり再生が一時停止したりする場合がある。コピー保護された動画は通常録音できない。

## 目的・背景

- ブラウザーのタブ音声と個人のGoogle Colab GPUを使い、音声分離、文字起こし、翻訳用テキスト生成、音声合成を組み合わせる。

## 依存関係

- Chrome拡張とGoogle Colab CLIを使用する。READMEはColab上でDemucs、Whisper、wav2vec2、Gemma 4、OmniVoiceを使用すると説明している。Googleアカウントが必要だが、APIキーやHugging Faceのアカウント・トークンは不要とされる。

## 実行条件

- READMEではChrome 140以降、Python 3.12以降、個人の無料Gmailアカウントが必要。Windows 11でテスト済みとされ、macOSとLinuxでの本プロジェクトの動作は未テスト。モデルの一部は非商用利用限定。

対応言語: READMEは英語動画を入力し、日常的な話し言葉のカンナダ語に吹き替える用途を説明している。その他の入力言語は現状うまく動作しないとされる。（出典: https://github.com/gouthamganeshm/live-dub）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをZIPで取得して展開するかcloneし、Windowsではstart.batを起動する。初回は表示されるリンクからGoogleにログインしてコードを入力し、準備完了を待つ。Chromeの拡張機能ページでデベロッパーモードを有効にし、extensionフォルダーを読み込む。動画を再生し、拡張機能の「Dub this tab」を選ぶ。終了時はスタジオのウィンドウでCtrl+Cを押す。

## 変更履歴

- 2026-12-29: 初回登録
