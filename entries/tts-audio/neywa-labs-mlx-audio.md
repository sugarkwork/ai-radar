---
name: "MLX-Audio"
genre: "tts-audio"
url: "https://github.com/Neywa-Labs/mlx-audio"
flags: ["unverified"]
risk_notes: "モデルごとの機能・出力品質は作者の記述に基づく。README内の一部の導入リンクはBlaizzy/mlx-audioを指しており、対象リポジトリとの同一性は未確認。"
repo: "Neywa-Labs/mlx-audio"
stars: 8480
forks: 838
open_issues: 90
size_kb: 108863
language: "Python"
created: "2024-11-27"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/cutetoxicguy/status/2120894389040124193"]
fetched_at: "2026-12-21T00:18:23.255129+00:00"
---

# MLX-Audio

## 出来ること

- READMEによると、音声合成、音声認識、音声間変換、音楽生成、動画からの音声生成に対応する。対応モデルでは音声クローニング、音声設計、ストリーミング生成が利用できる。OpenAI互換REST APIと対話型Web UIも紹介されている。

## 目的・背景

- AppleのMLXを基盤として、複数の音声モデルをMac上で扱うための共通CLIとPython APIを提供する。量子化モデルの利用にも対応すると説明されている。

## 依存関係

- MLXを基盤とする。Pythonパッケージはmlx-audio。Web UIや開発環境の導入例ではdev、serverの追加依存関係を指定している。個々の依存パッケージの版は添付READMEでは不明。

## 実行条件

- READMEの対象環境はmacOSとApple Silicon（Mシリーズ）。Python 3.11以上の表示がある。必要メモリはモデルと量子化設定によって異なり、具体的な最低容量は不明。リポジトリのライセンス表示はMIT。個別モデルの利用条件は別途確認が必要。

対応言語: TTSのKokoroは英語、日本語、中国語、フランス語、スペイン語、イタリア語、ポルトガル語、ヒンディー語。Qwen3-TTSは中国語、英語、日本語、韓国語など。（出典: https://github.com/Neywa-Labs/mlx-audio）
日本語対応: READMEではKokoroとQwen3-TTSの音声合成に日本語を明記。音声認識の日本語対応は添付範囲では不明。（出典: https://github.com/Neywa-Labs/mlx-audio）

## 最短手順

- 1. 対象環境で `pip install -U mlx-audio` を実行する。
2. READMEの例に従い、`mlx_audio.tts.generate --model mlx-community/Qwen3-TTS-12Hz-0.6B-CustomVoice-8bit --text 'Hello, world!' --voice Vivian` を実行する。
3. ストリーミングには `--stream`、ストリーミング音声の保存には `--stream --save` を指定する。複数区間を一つのファイルにまとめる場合は `--join_audio` を指定する。

## 変更履歴

- 2026-12-21: 初回登録
