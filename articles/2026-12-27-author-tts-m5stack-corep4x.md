---
name: "エッジ向け日本語TTSが続々登場！M5Stack CoreP4Xでベンチマークしてみた"
genre: "tts-audio"
url: "https://qiita.com/nnn112358/items/71e3ecd63e416d475bf3"
published: "2026-12-27"
flags: ["unverified"]
risk_notes: "ベンチマーク値は著者によるCoreP4X上の測定報告で、独立実測ではない。著者自身が測定条件は完全には揃っていないと説明しており、一部構成には著者がPIE処理を追加、漢字読みの方式を代用したものもある。記事は読みの正確さを測定していない。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/alfredplpl/status/2137424674741215660"]
fetched_at: "2026-12-28T20:43:34.801646+00:00"
---

# エッジ向け日本語TTSが続々登場！M5Stack CoreP4Xでベンチマークしてみた

## テーマ

- M5Stack CoreP4X（ESP32-P4）で動かす日本語TTSを比較し、速度、最初の音が出るまでの時間、SRAM・PSRAM使用量、Flash上のモデルと読みデータのサイズを整理する技術記事。

## 著者の主張

- 著者はCoreP4X上で10構成を比較し、chibi-ttsの蒸留移植版がRTF 0.083で最速、Koyori-TTS-NanoがTTFA平均29.9 ms、sanoTTS-jpがピークSRAM 4.6 KB、kome-tts ESP32移植版がピークPSRAM 622 KB、kome-tts 16 KB版が読みデータ込みで0.225 MBだったと報告している。総合1位はなく、優先する資源によって候補が異なるという結論。記事にはCoreP4X・ESP-IDF v5.5.xでの測定条件、6つの入力文、設定、構成別の比較表が掲載されている。

## 裏取り・注意点

- 記事に示された数字は著者の実機測定報告。著者は条件が完全には揃っていないと明記し、複数構成へのPIE処理追加、Koyori-TTS-Nanoとkome-ttsでの読み方式の代用、kome-tts各表の59KB版使用を説明している。記事では読みの正確さは測定していない。比較結果は本文記載の条件と構成に限って解釈する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と測定条件・比較表: https://qiita.com/nnn112358/items/71e3ecd63e416d475bf3

## 変更履歴

- 2026-12-28: 初回登録
