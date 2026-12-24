---
name: "SR Upscale"
genre: "image-gen"
url: "https://github.com/aoleg/SR-Upscale"
repo: "aoleg/SR-Upscale"
license: "MIT"
stars: 44
language: "C++"
created: "2026-12-16"
updated: "2026-12-24"
forks: 4
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 20870
archived: false
flags: ["unverified"]
risk_notes: "投稿はSageAttention-2対応を挙げていますが、確認できたREADMEにはSageAttention-2の記載がありません。READMEはFlashAttention-2と任意のINT8 attentionを記載しています。これは記載の有無であり、明示的な反証とは扱っていません。速度・VRAM値はREADMEにある作者の報告です。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/mapte_fireball/status/2133807216482521263"]
fetched_at: "2026-12-24T08:36:21.151696+00:00"
---

# SR Upscale

## 出来ること

- Kandinsky ImageSR 2.0のBF16／INT8チェックポイントと、Kandinsky ImageSR 2.0 Flash（2B）のINT8（ConvRot）で画像をアップスケールできます。READMEには動画処理、色の復元・白黒画像の着色・階調復元向けアダプターも記載されています。FlashAttention-2と任意のINT8 attentionについても説明があります。

## 目的・背景

- WindowsネイティブのC++アプリとして、CUDAカーネルを使う画像アップスケーラーを提供します。READMEはINT8重みをGPU上でINT8のまま処理する設計や、依存DLLを抑えた配布サイズを説明しています。

## 依存関係

- READMEによるとPython、cuDNN、cuBLASLtは不要で、グラフィックスドライバーを使用します。モデル重みは別途必要です。オプションのTAEF1高速VAEは、初めて有効にするとダウンロードされます。

## 実行条件

- README記載の条件はWindows 11（64-bit）とGeForce RTX 30シリーズ以降です。作者はRTX 5090でテストしたと述べています。READMEの空きGPUメモリの目安はINT8約6.5 GB、BF16約10.2 GB、Flash約4.1 GBで、タイル処理のステージ重複には約0.3 GB追加とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows向けアプリを起動し、別途用意した対応Kandinsky ImageSRモデルの重みを選んで画像を開くかドロップします。設定画面でエンジンなどを調整できます。モデル重みにはそれぞれのライセンスが適用されます。

## 変更履歴

- 2026-12-24: 初回登録
