---
name: "sanoTTS-jp"
genre: "tts-audio"
url: "https://github.com/ayutaz/sanoTTS-jp"
repo: "ayutaz/sanoTTS-jp"
license: "MIT"
stars: 79
language: "Python"
created: "2026-08-27"
updated: "2026-12-06"
forks: 2
open_issues: 4
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 4
size_kb: 55225
archived: false
flags: ["unverified"]
risk_notes: "READMEでは製品ではなくPoCと説明されている。品質値は人の聴取評価ではなく予測器のスコア。モデル重みはリポジトリのMITライセンスとは別条件で、帰属表示や出力用途の制限が記載されている。重みの利用前にLICENSE-MODEL.mdとMODEL_CARD.mdを確認すること。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:44:11.797759+00:00"
---

# sanoTTS-jp

## 出来ること

- 日本語の漢字かな交じり文またはかなを音声合成するTTSのPoC。READMEは、ESP32-S3上で動かすC99推論コア、ブラウザで試せるWebAssembly版、Arduino/PlatformIOライブラリを案内している。漢字入力では端末側の辞書経路またはホスト側OpenJTalk経路を使う構成が記載されている。

## 目的・背景

- READMEによると、sanoTTS論文の蒸留レシピを日本語に適用し、piper-plusを教師としてDuration、Acoustic、iSTFT Decoderの3モデルに蒸留する試み。英語向けの方法を日本語に適用する際の漢字G2Pとピッチアクセント等の課題を扱う。

## 依存関係

- README記載のC99推論コアの依存はlibmのみで、mallocを呼ばずarenaを使う。Arduino/PlatformIOの例ではM5Unified、指定されたPlatformIO ESP32プラットフォーム、Arduinoライブラリおよび音声重みのアーカイブを利用する。

## 実行条件

- READMEにはM5Stack CoreS3（ESP32-S3）向けの実機例があり、16 MB向けのビルド済みファームウェアを書き込む最短例を掲載。8 MB/4 MBのボードも辞書を小さくすれば動くとの作者説明があるが、読みの精度が落ちると記載。実際のボードや環境での独立確認はしていない。

対応言語: 日本語（漢字かな交じり文、かな）。README記載の対象は日本語TTS。（出典: https://github.com/ayutaz/sanoTTS-jp）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、16 MBのESP32-S3に `esptool.py --chip esp32s3 -p <ポート> write_flash 0x0 esp32s3-firmware-kanji-16mb.bin` を実行してファームウェアを書き込む。Arduino/PlatformIOから利用する場合はREADME掲載の依存設定を追加し、`tts.setSpeaker(&spk); tts.begin(); tts.say("今日は良い天気ですね。");` を呼ぶ。

## 変更履歴

- 2026-12-28: 初回登録
