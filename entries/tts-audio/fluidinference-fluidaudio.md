---
name: "FluidAudio"
genre: "tts-audio"
url: "https://github.com/FluidInference/FluidAudio"
repo: "FluidInference/FluidAudio"
license: "Apache-2.0"
stars: 3502
language: "Swift"
created: "2025-06-21"
updated: "2026-12-29"
forks: 598
open_issues: 36
commits_30d: 62
commit_cadence: "daily"
commits_90d: 100
size_kb: 299429
archived: false
flags: ["unverified"]
risk_notes: "READMEはKokoro TTSを「9 languages」と記載する一方、列挙している言語はEN、ES、FR、HI、IT、JA、PT、ZHの8種類。総数は確定できないため、列挙された言語と記載上の食い違いを併記。実機での動作や性能は独立検証していない。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/0xGky/status/2138656926657642875"]
fetched_at: "2026-12-31T21:13:53.325053+00:00"
---

# FluidAudio

## 出来ること

- READMEによると、FluidAudioはAppleデバイス向けのSwift SDKで、ローカル音声処理として音声認識（ASR）、テキスト読み上げ（TTS）、音声活動検出（VAD）、話者ダイアライゼーション、話者埋め込み抽出、音声強調を提供する。音声の逆テキスト正規化では、認識結果の「two hundred」を「200」のような表記に変換できると説明されている。READMEは推論をApple Neural Engine（ANE）にオフロードし、CPU使用量やメモリを抑える設計と説明している。これらは作者による機能説明で、独立実測ではない。

## 目的・背景

- READMEでは、プライバシーを保ちやすい端末内処理と、バックグラウンド処理・アンビエントコンピューティング・常時稼働の用途を想定している。

## 依存関係

- Swift SDK。READMEはSwift 6.0+およびmacOS・iOSを掲げ、モデルはCoreMLを使用すると説明している。

## 実行条件

- 対象プラットフォームはmacOSとiOS。READMEはApple Neural Engineでの推論を説明している。各モデルの個別要件はリンク先のモデル資料を参照。

対応言語: ASR: Parakeet TDTのバッチ認識は25の欧州言語と日本語。Parakeet EOUのストリーミングASRは英語のみ。TTS: KokoroはREADMEで9言語とされ、列挙はEN、ES、FR、HI、IT、JA、PT、ZH。PocketTTSはEN、DE、ES、FR、IT、PT。その他のTTSモデルにも個別の言語条件が記載されている。（出典: https://github.com/FluidInference/FluidAudio）
日本語対応: READMEはParakeet TDTのバッチASRについて日本語対応を明記。Kokoro TTSの列挙言語にもJAが含まれるが、同じ記述の「9 languages」と列挙数には食い違いがある。（出典: https://github.com/FluidInference/FluidAudio）

## 最短手順

- READMEは「just a few lines of code」でアプリに統合できると説明し、ASR、TTS、モデル別の資料へ案内している。具体的なコード例はREADME本文に含まれる提示範囲では確認できない。

## 変更履歴

- 2026-12-31: 初回登録
