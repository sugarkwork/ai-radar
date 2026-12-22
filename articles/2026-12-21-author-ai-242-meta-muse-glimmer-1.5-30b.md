---
name: "生成AI研究室(242)：Meta Muse Glimmer 1.5 30Bのローカル実行向け仕様・ベンチマークと検証予定"
genre: "article"
url: "https://make-profit.net/2026/12/21/genai-lab-242-meta-muse-glimmer-1-5-30b-dec-18-apache-2-0-dense-30b-vision-video-1m-context-local-agent-coding-gguf-ud-q4-k-xl-15-7gb-nvfp4-16-4gb-dflash-drafter-1-88gb-llama-cpp-35153-merged-deepswe/"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "GGUFのファイルサイズ・メモリ目安、DFlash採用率、RTX 5090速度などの数値は記事がunsloth／Metaの公表値として紹介しているもので、今回それぞれの配布ページや測定条件までは独立確認していない。記事は16GB×2環境での試験を今後の続報としており、記事中に作者の再現結果はない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Phantom_202601/status/2134771755885707489"]
fetched_at: "2026-12-22T09:15:49.960182+00:00"
---

# 生成AI研究室(242)：Meta Muse Glimmer 1.5 30Bのローカル実行向け仕様・ベンチマークと検証予定

## テーマ

- Meta Muse Glimmer 1.5 30Bのローカル利用に関する仕様、Meta公表ベンチマーク、量子化GGUFのサイズとメモリ目安、llama.cppの画像・動画対応状況、および作者が予定する実機検証条件をまとめた記事。

## 著者の主張

- 記事は、Muse Glimmer 1.5を30B密モデルとして紹介し、画像・動画入力と1,048,576トークンの文脈、Apache 2.0、GGUFの複数量子化版、DFlash下書きモデルを挙げる。DeepSWE v1.1 74.1、Terminal-Bench 4.1 34.9、OSWorld v2.1 32.1、RTX 5090で271.8 tok/sなどはMeta公表値として記載。作者は16GB×2環境での試験を予定項目として列挙しており、この記事内の実測結果ではない。

## 裏取り・注意点

- Metaのモデル資料では約29.6Bパラメータ、入力モダリティはテキスト・画像・動画、出力はテキスト、コンテキスト長は1M+、ライセンスはApache 2.0とされ、記事の主要なモデル仕様と整合する。Metaの公開ベンチマークにはDeepSWE v1.1 74.1、Terminal-Bench 4.1-AA 34.9、OSWorld v2.1 32.1が掲載されている。記事の速度・GGUF容量・メモリ・下書き採用率は記事が各配布者の公表値として紹介した情報であり、今回独立再測定していない。記事のllama.cpp対応記述は2026-12-21時点の説明として読むこと。実用上の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文（公開日2026-12-21、作者の記載と検証予定）：https://make-profit.net/2026/12/21/genai-lab-242-meta-muse-glimmer-1-5-30b-dec-18-apache-2-0-dense-30b-vision-video-1m-context-local-agent-coding-gguf-ud-q4-k-xl-15-7gb-nvfp4-16-4gb-dflash-drafter-1-88gb-llama-cpp-35153-merged-deepswe/

Metaモデル概要・ベンチマーク：https://dev.meta.ai/models/muse-glimmer
Meta公式モデルカード：https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B
Meta公式llama.cpp手順：https://github.com/meta-models/meta-oss-cookbook/blob/main/muse-glimmer/inference-server/llama-cpp.md

## 変更履歴

- 2026-12-22: 初回登録
