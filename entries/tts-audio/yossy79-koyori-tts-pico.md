---
name: "Koyori-TTS Pico"
genre: "tts-audio"
url: "https://github.com/yossy79/Koyori-TTS-Pico"
repo: "yossy79/Koyori-TTS-Pico"
license: "Apache-2.0"
stars: 9
language: "Python"
created: "2026-12-27"
updated: "2026-12-28"
forks: 1
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 283
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・サイズ・プライバシー挙動は独立に実機検証していない。モデルと生成音声にはコードとは別のモデル・話者条件が適用される。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:43:48.361997+00:00"
---

# Koyori-TTS Pico

## 出来ること

- かなを入力してブラウザー内で音声合成し、WAV（24 kHz・16ビット・モノラル）で保存できる。READMEによると、QRコードにデモURLと音響モデル全データを含め、読み込んだページ上でモデルを復元する。入力は160文字まで、音声は最長約36秒。

## 目的・背景

- 音響モデルを4ビット量子化して996バイトに収め、QRコード1枚からスマートフォンで試せるようにする構成。README記載では、同じ16次元の残差層を4回共有して重みを1組にしている。996バイトは音響モデル単体の非圧縮サイズで、発声器やかな処理のコード等は含まない。

## 依存関係

- READMEには初回ページ読み込み時に通信が必要とある。音声合成はブラウザー内で行うと説明されている。

## 実行条件

- スマートフォン等でデモページを開き、例文を選ぶか、ひらがな・カタカナで発音どおりに入力して再生する。漢字・数字はかなに直す。初回のページ読み込みには通信が必要。

対応言語: 音声合成の入力はひらがな・カタカナ。READMEの説明は日本語音声モデルおよびこよりの声を対象としている。（出典: https://github.com/yossy79/Koyori-TTS-Pico）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEのデモURLまたはQRコードを開く。2. 例文を選ぶか、かなを入力する。必要なら空白または `|` でアクセントのまとまりを分け、アクセント核の直後に `↓` を置く。3. 「再生する」を押す。必要に応じてWAVを保存する。

## 変更履歴

- 2026-12-28: 初回登録
