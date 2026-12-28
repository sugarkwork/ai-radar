---
name: "Hermes Face"
genre: "tts-audio"
url: "https://github.com/jungwoos/hermes-plugin-face"
repo: "jungwoos/hermes-plugin-face"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-09"
updated: "2026-12-10"
forks: 0
open_issues: 0
commits_30d: 18
commit_cadence: "weekly"
commits_90d: 18
size_kb: 181
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・性能と手順の実用性、再現性は独立確認していない。Apple Silicon、各音声モデル、任意のAvatarVoiceランタイム等の実行条件がある。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/GitTrend0x/status/2130875176963199444"]
fetched_at: "2026-12-28T06:19:46.739618+00:00"
---

# Hermes Face

## 出来ること

- READMEでは、Hermes Agent用の音声会話プラグインとして、連続ハンズフリー聴取、発話による割り込み、音声に反応するリップシンクアバター、文単位のLLMからTTSへのストリーミングを案内している。Hermes Desktopプラグインと、ローカルWi-FiまたはTailscale経由のモバイルPWAを掲載。これらはREADME上の説明で、独立した動作確認はしていない。

## 目的・背景

- Hermes Agentとの音声対話をデスクトップまたはモバイルブラウザーから行い、アバター表示やツール実行中の音声応答を組み合わせるプラグインとして紹介されている。

## 依存関係

- README記載の音声構成は、韓国語が既定でmlx-whisper（whisper-large-v3-turbo）とQwen3-TTS-0.6B（mlx-audio）、英語がParakeet 0.6B v2（parakeet-mlx）とGradium Phonon 31m-en。任意のAvatarVoiceランタイムはCC BY-NC 4.0として説明され、セットアップ時に明示的な同意を求める。

## 実行条件

- READMEはApple Siliconの統合メモリー上でMLX音声モデルを動かす構成を説明している。`hermes face start`は8788番ポートでローカルサーバーを起動し、Tailscale利用時はローカルの`tailscale` CLIを呼び出す。モバイルブラウザーのマイク利用にはHTTPSが必要との記載がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載手順: `hermes plugins install jungwoos/hermes-plugin-face`で導入し、`hermes face setup --lang all --accept-cc-by-nc`で音声環境をセットアップ、`hermes face start`で起動する。Tailscale経由の場合は`hermes face start --tailscale`。診断は`hermes face doctor`、ベンチマークは`hermes face benchmark --lang all`。手順の再現性は未確認。

## 変更履歴

- 2026-12-28: 初回登録
