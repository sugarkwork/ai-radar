---
name: "MobiInfer · Android"
genre: "model-serving"
url: "https://github.com/IPADS-SAI/Mobiinfer-Android"
flags: ["unverified"]
risk_notes: "READMEのライセンス表示はApache-2.0に加えてcommercial termsを示す。商用利用の具体的な契約条件は添付READMEでは確認できない。性能値は作者報告。"
repo: "IPADS-SAI/Mobiinfer-Android"
stars: 441
forks: 52
open_issues: 16
size_kb: 187341
language: "C++"
created: "2026-10-15"
updated: "2026-12-20"
archived: false
license: "Apache-2.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-20"
first_seen: "2026-12-20"
sources: ["https://x.com/NFT_Chen/status/2134651827127984560"]
fetched_at: "2026-12-20T21:23:46.449640+00:00"
---

# MobiInfer · Android

## 出来ること

- 対応するSnapdragon搭載Android端末でMoEモデルをローカル推論する。Hexagon NPU、Vulkan GPU、CPUのバックエンドを掲げる。Qwen4-35B-A3Bなどの対話モデルとMOSS-Imageによる画像生成を掲載している。作者は16GB端末でゲームとの分割画面同時実行時に45.4 tok/sと報告している。

## 目的・背景

- 大規模MoEの専門家重みをフラッシュストレージに置き、必要に応じてHTPへ読み込む。層をまたぐ先読み、DFlash2 / DSparkによる投機サンプリング、メモリ圧力に応じた専門家キャッシュの伸縮を組み合わせる構成。

## 依存関係

- llama.cpp-omniをベースとし、推奨モデルはアプリからModelScope経由で取得する。Qwen4-35B-A3BのNPU用パッケージには主モデル、DFlash2 Q4_0草稿モデル、40層のtiled専門家重みが含まれる。

## 実行条件

- READMEが明示する対応端末はSnapdragon 8 Elite、8 Elite Gen 5、8 Elite Gen 6搭載Androidスマートフォン。推奨Q2_Kモデルの取得容量は約25GB。設定画面でメモリ予算、コンテキスト長、自適応DMA制御を調整できると説明されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ReleasesからAndroid APKを取得し、必要に応じて設定でインストール元を許可してインストールする。
2. アプリのモデル管理でQwen4-35B-A3B (Q2_K, NPU)を選び、ダウンロードする。
3. モデルを選択して対話を開始する。

## 変更履歴

- 2026-12-20: 初回登録
