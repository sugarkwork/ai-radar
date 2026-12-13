---
name: "irodori-cpu"
genre: "tts-audio"
url: "https://github.com/nyosegawa/irodori-cpu"
repo: "nyosegawa/irodori-cpu"
license: "Apache-2.0"
stars: 110
language: "C++"
created: "2026-12-12"
updated: "2026-12-13"
forks: 8
open_issues: 0
commits_30d: 30
commit_cadence: "daily"
commits_90d: 30
size_kb: 1580
archived: false
flags: ["unverified"]
risk_notes: "READMEでは、本人の同意なく他人の声をまねること、および人をだます音声の作成を禁止しています。モデルの利用前に各モデルカードの倫理上の制限を確認してください。"
type: "repo"
added: "2026-12-13"
first_seen: "2026-12-13"
sources: ["https://x.com/mohritaroh/status/2132047856970166672"]
fetched_at: "2026-12-13T10:22:23.602305+00:00"
---

# irodori-cpu

## 出来ること

- READMEによると、irodori-cpuはIrodori-TTS v5-Smallとv5-Small-MFをCPUで動かし、参照音声の声や文章で指定した声でテキストを読み上げてWAVEファイルに出力します。`say`で音声生成、`voice`で参照音声からvoice file作成、`worker`でJSON Lines形式のリクエスト処理ができます。READMEは速度・メモリ・CERの測定値も掲載していますが、これらはリポジトリ作者の報告です。前の音声の続きを話す機能とストリーミングには対応せず、1リクエストあたりの生成は最大60秒です。

## 目的・背景

- GPUのないコンピュータで日本語音声合成モデルIrodori-TTSを動かすためのランタイムです。READMEは、PythonとCUDAを必要とせず、モデルを初回利用時に取得すると説明しています。

## 依存関係

- README記載では、配布バイナリの利用にPythonやCUDAは不要です。ソースからビルドする場合はCMakeとC++17対応コンパイラが必要です。モデルファイルは初回利用時に取得されます。

## 実行条件

- README記載のインストール対象はx86-64 Linux（glibc 2.34以降）です。AVX-512のないCPUでも動作するとしていますが、速度が数倍遅くなる場合があります。`bf16`にはAVX512_BF16、`int8`にはAVX512_VNNIが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順例（x86-64 Linux、glibc 2.34以降）:

```sh
curl -fsSL https://raw.githubusercontent.com/nyosegawa/irodori-cpu/main/install.sh | sh
irodori-cpu pull irodori-tts-v5-mf
irodori-cpu voice me.wav me.voice.gguf
irodori-cpu say irodori-tts-v5-mf --voice me.voice.gguf --text "[笑い]明日の東京は晴れです。" -o out.wav
```

READMEには、v5-Smallで`--voice-caption`と`--instructions`を指定する生成例、Museエージェントへの依頼例もあります。上記はREADME上の手順であり、ここでは実行・再現性を確認していません。

## 変更履歴

- 2026-12-13: 初回登録
