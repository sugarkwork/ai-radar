---
name: "生成AI研究室(222) TaoMate-RefVSR：参照写真で導くH3用2段階動画超解像"
genre: "video-gen"
url: "https://make-profit.net/2026/12/18/genai-lab-222-taomate-refvsr-taobao-reference-guided-two-step-video-super-resolution-480p-to-2k-minimax-h3-ref2va-lora-rank-128-3d-latent-upsampler-3-86gb-dec-10-comfyui-branch-single-gpu-121f-10min-1/"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "画質比較および各実装の速度・メモリ値は記事と公式README等が紹介する作者側の報告で、この記事の著者自身は未実測。比較手法間で入力処理や参照画像の条件が異なることも公式READMEに記載されている。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133688651565711593"]
fetched_at: "2026-12-24T23:34:18.618206+00:00"
---

# 生成AI研究室(222) TaoMate-RefVSR：参照写真で導くH3用2段階動画超解像

## テーマ

- TaoMate-RefVSRを使い、低解像度で作った動画の動きを保ちながら、参照写真を手がかりに細部を補って2Kへ拡大する方法。記事は本体の仕組みと、ComfyUIブランチ、コミュニティ製ノード、tela、Temporal Upscalerでの利用状況を解説する。

## 著者の主張

- 著者によると、TaoMate-RefVSRはH3-Ref2VAを基盤とし、3D潜在アップサンプラとrank/alpha 128のLoRAを組み合わせて、全クリップを2回のEulerステップで処理する。参照画像は複数指定でき、プロンプト内のPicture番号と渡す順序を合わせる。著者は公式比較で、刻印や刺繍などの細部がNVIDIA Open-H3 ICより読みやすく、MiniMax公式2K APIに近い例があったと紹介している。公式ComfyUIブランチの実行例として、121フレームの480p動画を2Kへ約10分で処理し、ピークVRAM 19.20 GiBと報告している。

## 裏取り・注意点

- TaoLiveAIGCの公式READMEには、ComfyUIでの導入・実行手順、480pから2Kへの推論例、参照画像の順序、2ステップ設定、Linux/Python 3.10以降/NVIDIA GPU/CUDA対応PyTorch/FFmpeg等の条件が記載されている。公式READMEも、単一GPUの121フレーム処理例として約10分、VRAM 19.20 GiB、ホストRSS 50.23 GiBを報告し、Windows対応は実験的としている。比較結果は作者側の提示であり、方式ごとにプロンプト・参照画像・前処理・エンコード条件が異なる。記事著者は未実測。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文とTaoLiveAIGC公式リポジトリのREADMEを参照。記事の公開日はページ表示に基づく。

## 変更履歴

- 2026-12-24: 初回登録
