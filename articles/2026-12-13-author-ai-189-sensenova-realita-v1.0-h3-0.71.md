---
name: "生成AI研究室(189) SenseNova-Realita V1.0——H3 を「0.71 秒ずつ生成して次へつなぐ」造りに変えたデジタルヒューマン"
genre: "video-gen"
url: "https://make-profit.net/2026/12/13/genai-lab-189-sensenova-realita-v1-0-dec-10-minimax-h3-based-streaming-digital-human-chunked-17-frames-0-71s-prompt-switch-24-hour-continuous-refa2v-refa2va-ref2va-4-step-real-time-24fps-8x5090-768p-4/"
published: "2026-12-13"
flags: ["unverified"]
risk_notes: "記事の「RTX 5090 1枚でも実行」について、公式READMEで確認できるのは単一GPU用FP8プリセットの提供までで、速度のベンチマーク値は掲載されていません。記事も1枚構成の速度は数値なしと記載しています。24時間連続生成と速度値は公式のデモ・オフラインベンチマークの説明に基づくもので、一般環境での実用性を独立確認した結果ではありません。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Phantom_202601/status/2131922849141326088"]
fetched_at: "2026-12-27T06:24:11.002302+00:00"
---

# 生成AI研究室(189) SenseNova-Realita V1.0——H3 を「0.71 秒ずつ生成して次へつなぐ」造りに変えたデジタルヒューマン

## テーマ

- SenseNova-Realita V1.0の音声・動画チャンク生成と、動き指示の切り替え方法、推論構成を紹介する解説記事。

## 著者の主張

- 著者は、MiniMax H3を基盤に17フレーム（24fpsで約0.71秒）単位の生成へ変更し、音声駆動、参照音声による声の指定、長時間生成に対応すると説明しています。記事ではLightX2V使用時のRTX 5090複数GPU構成の速度値や、単一GPU向けFP8プリセットにも触れています。

## 裏取り・注意点

- SenseNova公式READMEは、17フレームごとの動き指示、Ref2VA・RefA2V・RefA2VAの各モード、最大24時間のデモ、RTX 5090を4基使う544pおよび8基使う768pのオフラインベンチマークを掲載しています。公式READMEでは単一RTX 5090（32GB）用FP8プリセットも案内されていますが、その構成の速度値は示されていません。ネイティブ推論環境としてLinux、Python 3.11.13、CUDA 12.6、PyTorch 2.13.0が記載され、既定構成はNVIDIA Hopper GPU 4基です。記事の手順・仕様説明はナレッジ情報として掲載し、実機での再現性は未確認です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文、[SenseNova-Realita公式README](https://github.com/OpenSenseNova/SenseNova-Realita/blob/main/README.md)、[SenseNova公式プロジェクトページ](https://www.sensenova.ai/realita)、[公式Hugging Faceモデルカード](https://huggingface.co/sensenova/SenseNova-Realita-V1.0)。

## 変更履歴

- 2026-12-27: 初回登録
