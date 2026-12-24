---
name: "TaoMate-RefVSR：参照写真を使うMiniMax H3動画の2段階超解像"
genre: "video-gen"
url: "https://x.com/Phantom_202601/status/2133688938992927003"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "記事の著者は自身では未実測と記載。紹介された動作・計測の実用性や再現性は独立確認されていない。比較条件も手法間で異なる。"
type: "article"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/Phantom_202601/status/2133688938992927003"]
fetched_at: "2026-12-24T23:32:33.321811+00:00"
---

# TaoMate-RefVSR：参照写真を使うMiniMax H3動画の2段階超解像

## テーマ

- TaoLiveAIGCのTaoMate-RefVSRを紹介する解説。低解像度の動画を参照写真で導き、MiniMax H3 Ref2VAを使って高解像度化する手法と、ComfyUI・telaなどの実装を扱う。

## 著者の主張

- 記事によると、潜在アップサンプラで拡大した後、H3-Ref2VAにrank/alpha 128のLoRAを適用し、Euler 2 stepで仕上げる。参照画像を複数渡せ、入力動画全体を各stepで処理する。記事は公式README等に基づく比較と実装別の計測値も整理している。

## 裏取り・注意点

- 配布元READMEには、参照画像付きの2段階動画超解像、ローカルComfyUI手順、Linux・Python 3.10以降・NVIDIA GPU・CUDA対応PyTorch等の条件が記載されている。記事の計測値は著者自身の実測ではなく、配布元または実装作者による値として紹介されている。比較では入力処理、参照画像、実装や実行環境が異なるため、速度・画質の単純比較には使えない。実用性と再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 解説記事: https://make-profit.net/2026/12/18/genai-lab-222-taomate-refvsr-taobao-reference-guided-two-step-video-super-resolution-480p-to-2k-minimax-h3-ref2va-lora-rank-128-3d-latent-upsampler-3-86gb-dec-10-comfyui-branch-single-gpu-121f-10min-1/
配布元README: https://github.com/TaoLiveAIGC/TaoMate-RefVSR

## 変更履歴

- 2026-12-24: 初回登録
