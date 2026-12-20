---
name: "chibi-tts"
genre: "tts-audio"
url: "https://github.com/simulacra-inc/chibi-tts"
repo: "simulacra-inc/chibi-tts"
license: "Apache-2.0"
stars: 133
language: "Python"
created: "2026-11-24"
updated: "2026-12-20"
forks: 4
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 2113
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べるv0.2.0での約1.5倍の高速化、CPU環境、音声が変わらないという比較は、提示されたREADMEでは確認できない。READMEのブラウザ実行は別リポジトリのchibi-runtimeに言及しており、投稿のデモやMecari検証用ボタンの詳細も確認できない。"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/yomimimicf/status/2134630420113211826"]
fetched_at: "2026-12-20T23:16:26.623529+00:00"
---

# chibi-tts

## 出来ること

- 公式READMEによると、テキストを入力して24 kHzの音声を出力する日本語音声合成器。読みとアクセントの決定にはchibi-yomiを使う。READMEはブラウザで動かす場合に別リポジトリのchibi-runtimeを案内している。投稿者はランタイムv0.2.0で高速化し、手元のCPU環境で生成速度が約1.5倍、声は変わらなかったと報告しているが、この比較はREADMEで独立に確認できない。

## 目的・背景

- 公式READMEの説明では、chibi-yomiが文を音素とアクセント情報に変換し、音声モデルが音声を合成する。README掲載の品質・速度ベンチマークは、学習データから取り分けた191文を使った評価で、速度測定条件はChrome、Apple M5、1スレッド、chibi-ttsとchibi-yomiのint4。投稿にあるCPU環境での速度比較とは条件が異なる。

## 依存関係

- 音声合成にはPython 3.11以降、uv、PyTorch、NumPy、soundfile、safetensors、chibi-yomi、そのチェックポイントと英単語辞書が必要とREADMEに記載。CPUでも実行可能。データ作成と学習にはdata extraが必要で、教師音声をローカル生成する場合はspeech.cpp、Modalで行う場合はModalアカウントとmodal extraが必要。GPUのない環境でadd-voiceを行う場合はspeech.cppの代わりにirodori-cpuが必要。

## 実行条件

- README記載の基本導入手順は `git clone https://github.com/simulacra-inc/chibi-tts.git`、`cd chibi-tts`、`uv sync`。Python 3.11以降とuvが必要。最小利用例では `chibi_tts.infer` の `load` と `speak`、`chibi_tts.text` の `reader` を使い、モデルとyomiを読み込んでテキストと音声名を指定する。READMEの例では音声名にyamatoまたはmioを指定している。

対応言語: 日本語テキストの音声合成。READMEでは日本語の例文とyamato/mio音声を掲載。（出典: https://github.com/simulacra-inc/chibi-tts）
日本語対応: 日本語入力に対応する音声合成器とREADMEが明記。（出典: https://github.com/simulacra-inc/chibi-tts）

## 最短手順

- 公式READMEの例: `from chibi_tts.infer import load, speak` と `from chibi_tts.text import reader` を読み込み、`model = load("chibi-tts-small")`、`yomi = reader("chibi-yomi-base", "words.tsv")` としてから、`wave, utterances = speak(model, yomi, "おはようございます。今日はいい天気ですね。", "yamato")` を実行する。CLI例は `uv run chibi-tts speak --model chibi-tts-small --yomi chibi-yomi-base --yomi-words words.tsv --voice mio --text "はじめまして。" --output hello.wav`。

## 変更履歴

- 2026-12-20: 初回登録
