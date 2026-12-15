---
name: "Mach Boom"
genre: "tts-audio"
url: "https://huggingface.co/SyzygyResearch/Mach-Boom"
model: "SyzygyResearch/Mach-Boom"
license: "apache-2.0"
downloads: 0
likes: 28
created: "2026-11-10"
updated: "2026-11-10"
flags: ["unverified"]
risk_notes: "公式モデルカードのベンチマーク手順と環境は記載されていますが、独立した再現確認はしていません。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/Machinedelusion/status/2121084889701441963"]
fetched_at: "2026-12-15T07:30:05.827682+00:00"
---

# Mach Boom

## 出来ること

- 英語テキストから音声を合成するTTSモデル。作者のモデルカードでは、Mach BoomをPhonon 31mを3.5 bits per weightで圧縮したモデルと説明し、18.2 MB、単一CPUコアで実時間の8〜10倍の合成速度を掲げています。モデルカード内の比較試験では、250件の英語テスト文に対する単語誤り率をMach Boom 5.18%、Kokoro 82M 14.07%と報告しています。これらの速度・品質値は作者の記載したベンチマーク結果であり、独立実測ではありません。

## 目的・背景

- 数字、日付、時刻、金額、単位、コード、略語を含む英語文での音声合成と、CPU上での軽量・高速な実行を目的として作者が提示しています。

## 収録ファイル

- モデルカードは配布モデルを18.2 MBと記載しています。初回実行時にCPU向けカーネルをコンパイルすると説明し、voices/にZoey、Juniper、Everly、Harperの4音声を同梱としています。

## 実行条件

- 公式モデルカード記載の条件はLinux x86-64、Python 3.8以上、numpy、tokenizers、およびgccまたはclangです。CPU向けカーネルはAVX-512 VBMI、AVX-512、AVX2、汎用Cをカバーすると記載されています。

対応言語: 音声合成の入力言語として英語。（出典: https://huggingface.co/SyzygyResearch/Mach-Boom）
日本語対応: 英語TTSモデルと明記。日本語TTS対応はモデルカードで確認できない。（出典: https://huggingface.co/SyzygyResearch/Mach-Boom）

## 使い方

- 公式モデルカードの手順は次の通りです。

```sh
hf download SyzygyResearch/Mach-Boom --local-dir mach-boom
cd mach-boom
pip install numpy tokenizers
python tts.py "Your booking reference is AB-4471-Z, and the meeting moved to 3:30 p.m." -o out.wav --voice Zoey
```

スレッド数の指定例は `python tts.py "..." -o out.wav --threads 4`。ストリーミング例は `python tts.py "..." --pcm --first 2 | aplay -q -r 24000 -f S16_LE` です。

## 変更履歴

- 2026-12-15: 初回登録
