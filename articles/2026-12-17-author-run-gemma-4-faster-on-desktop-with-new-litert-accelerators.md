---
name: "Run Gemma 4 faster on desktop with new LiteRT accelerators"
genre: "article"
url: "https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "性能・電力値はGoogle社内ベンチマークの報告で、記載された機器・モデル・設定・比較対象に依存する。記事外での再現性や他環境での効果は未確認。"
type: "article"
added: "2026-12-19"
first_seen: "2026-12-19"
sources: ["https://x.com/googlegemma/status/2133956601996591566"]
fetched_at: "2026-12-19T03:21:55.125579+00:00"
---

# Run Gemma 4 faster on desktop with new LiteRT accelerators

## テーマ

- LiteRTの新しいデスクトップ向けアクセラレータを使い、Gemma 4をNVIDIA RTX GPU、Apple Neural Engine、Intel NPUで実行する技術と導入先を紹介するGoogle公式技術記事。

## 著者の主張

- 記事は、LiteRTがWindows、macOS、LinuxでGemma 4を実行でき、新バックエンドによりモデルや構成によって最大1.6倍高速化し、NPUでは消費エネルギーも低減すると説明している。例として、RTX 5080上のGemma 4 26B-A4B（64kコンテキスト）ではllama.cpp比でprefill 1.6倍・decode 1.4倍、M4 Pro上のGemma 4 E2BではMetal GPU比で要約が1.5倍速くエネルギー消費が13.2分の1、Intel Core Ultra 9 386H上のGemma 4 12Bでは統合GPU比でdecode約1.3倍かつSoC decodeエネルギー約半分と報告。これらは著者による記述・Google社内ベンチマークの結果であり、独立測定として確認された値ではない。

## 裏取り・注意点

- 記事は、TensorRT RTXのWindows/Linuxアプリ向けクイックスタート、Apple Core AIのmacOS/iOS向けクイックスタート、OpenVINOのIntel NPU向けクイックスタートを案内する。Intel向けはLiteRT APIでNPUバックエンドを選択し、対応グラフ演算をOpenVINOへ委譲し、CPUフォールバックを利用できると説明。NVIDIAの長文脈実行では128k・256kに少なくとも20 GiBの空きホストメモリが必要と記載されている。各性能値は特定の機器・モデル・設定・比較対象によるもので、結果は構成により変わる。記事の手順に基づく実機動作や、記事記載条件以外での再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Google Developers Blog, “Run Gemma 4 faster on desktop with new LiteRT accelerators” (2026-12-17): https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/

## 変更履歴

- 2026-12-19: 初回登録
