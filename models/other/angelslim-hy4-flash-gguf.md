---
name: "Hy4-flash GGUF"
genre: "other"
url: "https://huggingface.co/AngelSlim/Hy4-flash-GGUF"
model: "AngelSlim/Hy4-flash-GGUF"
license: "GGUF配布ページでは明記を確認できず。Tencent公式READMEはHy4-flashをTencent Hy Licenseとしている。GGUF版への適用条件は未確認。"
downloads: 225891
likes: 116
created: "2026-11-16"
updated: "2026-11-25"
flags: ["unverified"]
risk_notes: "GGUF配布ページには独立したライセンス表記を確認できない。Tencent公式READMEは基底モデルをTencent Hy Licenseとしているが、その条件がこのGGUF配布物にどう適用されるかは未確認。速度結果は配布者による特定環境での報告。GGUF版での日本語対応は確認できない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/TencentAI_News/status/2122913625228857626"]
fetched_at: "2026-12-23T15:33:37Z"
---

# Hy4-flash GGUF

## 出来ること

- Tencent/Hy4-flashを基にしたGGUFモデル。配布者は複数の量子化形式と、llama.cppなどでの利用手順を掲載している。

## 目的・背景

- 配布者がHy4-flashを複数の量子化形式にして公開したモデル。配布者はQ4_K_Mを標準的な選択肢として案内し、より小さい形式も掲載している。

## 収録ファイル

- 配布者記載の形式とサイズ：Q4_K_M 156.79 GiB、SPARK-4Bit 151.3 GiB、SPARK-4Bit-Fast 148.6 GiB、Q3_K 144.70 GiB、IQ2-AH 125.73 GiB。

## 実行条件

- 配布ページにはmacOS/Linux向けのllama.cpp導入例と、Windows向けWinGet導入例がある。掲載形式のファイルサイズは約125.73～156.79 GiB。必要メモリは形式、実行エンジン、設定により異なる。

対応言語: GGUFモデルカードのメタデータにはzhとenが記載されているが、これだけでは入出力の対応言語を確定できない。（出典: https://huggingface.co/AngelSlim/Hy4-flash-GGUF/raw/main/README.md）
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページ掲載のllama.cpp手順では、macOS/Linuxは `curl -LsSf https://llama.app/install.sh | sh`、Windowsは `winget install llama.cpp` で導入し、`llama serve -hf AngelSlim/Hy4-flash-GGUF:Q4_K_M` でサーバーを起動、または `llama cli -hf AngelSlim/Hy4-flash-GGUF:Q4_K_M` でCLI実行する。掲載手順の実用性・再現性は独立確認していない。

## 変更履歴

- 2026-12-23: 初回登録
