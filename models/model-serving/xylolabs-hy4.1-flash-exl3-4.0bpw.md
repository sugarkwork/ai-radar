---
name: "Hy4.1-flash EXL3 4.0bpw (Xylolabs)"
genre: "model-serving"
url: "https://huggingface.co/Xylolabs/Hy4.1-flash-EXL3-4.0bpw"
model: "Xylolabs/Hy4.1-flash-EXL3-4.0bpw"
license: "other"
flags: ["unverified"]
risk_notes: "GPU 84 GBとSSD 33 GBの要件および評価値は配布者の記載で、独立した実機検証ではない。配布者のメモリ表記は「SSD上のngram_embedding.safetensors」（RAM配置も可）。投稿の「GPU 84GB＋SSD Engram 33GB」は配布ページの表現に沿うが、実環境でのピークメモリや速度は未確認。"
downloads: 442
likes: 2
created: "2026-12-24"
updated: "2026-12-29"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136974720771805564"]
fetched_at: "2027-01-02T00:32:00Z"
---

# Hy4.1-flash EXL3 4.0bpw (Xylolabs)

## 出来ること

- Tencent Hy4.1-flashをEXL3 4.0 bpwで量子化したモデル配布物。配布ページはテキスト・画像入力とテキスト生成に対応すると説明し、TabbyAPIを使ったローカル起動手順を掲載している。

## 目的・背景

- 配布者はファイルサイズを114.7 GBとし、同ページで比較した別の4.0 bpw配布物より小さく、記載したKL divergenceが低いと報告している。これは配布者掲載の比較結果であり、独立評価ではない。

## 収録ファイル

- Hugging FaceのモデルリポジトリにあるEXL3量子化重み。配布ページはEXL3 4.0 bpwと記載。

## 実行条件

- 配布ページ記載ではGit、Python 3.10～3.14、NVIDIA GPUが必要。TabbyAPIを使い、ExLlamaV3 v1.7.5以降で実行する。32K設定のメモリ要件としてGPU 84 GBとSSD上のngram_embedding.safetensors 33 GBを記載し、EngramをRAMに置く設定も案内している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの手順は、TabbyAPIを取得して依存関係を更新し、`hf download Xylolabs/Hy4.1-flash-EXL3-4.0bpw --local-dir models/Hy4.1-flash-EXL3-4.0bpw`で取得後、`./start.sh --model-name Hy4.1-flash-EXL3-4.0bpw --max-seq-len 32768 --cache-size 32768 --vision true`で起動するもの。

## 変更履歴

- 2027-01-02: 初回登録
