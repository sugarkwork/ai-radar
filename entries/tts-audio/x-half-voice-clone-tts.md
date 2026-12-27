---
name: "voice-clone-tts"
genre: "tts-audio"
url: "https://github.com/x-half/voice-clone-tts"
flags: ["unverified"]
risk_notes: "README記載の機能・無料公開デモの説明は作者による記述で、独立した動作確認は未実施。公開デモの稼働状況は変動し得る。リポジトリのライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "x-half/voice-clone-tts"
stars: 278
forks: 35
open_issues: 0
size_kb: 12
language: "Python"
created: "2026-12-09"
updated: "2026-12-12"
archived: false
license: "unknown"
commits_30d: 6
commits_90d: 6
commit_cadence: "weekly"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/YanzhuT95936/status/2132030256697774423"]
fetched_at: "2026-12-27T01:44:54.551928+00:00"
---

# voice-clone-tts

## 出来ること

- READMEによると、短い参照音声とその逐語的なテキストを指定し、VoxCPM2を使って音声を生成する。約120文字を超える文章は文の区切りで分割して生成し、短い間を挟んで結合すると説明されている。複数の音声を使う場合は、利用者が参照音声とテキストの組を用意して音声名を指定する。

## 目的・背景

- 利用者自身の声、または話者の同意を得た声を参照音声として使う汎用のMuseスキルとして案内されている。リポジトリには音声クリップやサンプル音声は含まれない。

## 依存関係

- READMEではPython 3標準ライブラリのみと説明されている。ffmpegは任意だが推奨。音声生成にはHugging Face Spaces上のOpenBMB公開デモを利用すると記載されている。

## 実行条件

- READMEの手順では、背景音や音楽のない3〜10秒の音声を `reference/ref.wav` に置き、音声内容と一字一句一致するテキストを `reference/prompt.txt` に置いて実行する。別の参照音声は `--ref` と `--prompt-text` でも指定できる。作者はAPIキーとローカルGPUは不要と説明している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. 3〜10秒の参照音声を `reference/ref.wav` に置く。2. 音声の正確な文字起こしを `reference/prompt.txt` に置く。3. `python3 scripts/voxcpm_say.py --text "你好，这是一条测试语音" --out test.wav` を実行する。長文は文の区切りで分割される。READMEによると、デモがMP3形式のデータを返す場合があり、ffmpegがあれば変換し、なければ実際の形式に合った拡張子で保存する。

## 変更履歴

- 2026-12-27: 初回登録
