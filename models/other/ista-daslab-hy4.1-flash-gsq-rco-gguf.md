---
name: "Hy4.1-flash GSQ-RCO GGUF"
genre: "other"
url: "https://huggingface.co/ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF"
model: "ISTA-DASLab/Hy4.1-flash-GSQ-RCO-GGUF"
license: "other"
downloads: 186545
likes: 108
created: "2026-12-26"
updated: "2026-12-28"
flags: []
type: "model"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/ai_hakase_/status/2137686245530591579"]
fetched_at: "2026-12-29T01:33:08Z"
---

# Hy4.1-flash GSQ-RCO GGUF

## 出来ること

- Hy4.1-flashをGSQとRCOで非均一量子化したGGUF形式の4ビルド（IQ2_XXS、IQ2_S、Q2_K_XL、Q3_K_S）を提供する。モデルカードでは画像入力対応の220BパラメータMoEモデルとして説明されている。

## 目的・背景

- モデルカードによると、GSQで各テンソルの候補量子化を作り、RCOでサイズ予算内に収まる量子化形式をテンソル単位で割り当てる。単一の量子化形式を全テンソルに適用する方式とは異なる。

## 収録ファイル

- 4種類のモデルGGUFに加え、全ビルドで必要な共有Engramテーブル `Hy4.1-flash-Engram-BF16.gguf`（126.72 GB）を掲載。モデルファイルはIQ2_XXS 44.41 GB、IQ2_S 54.10 GB、Q2_K_XL 58.93 GB、Q3_K_S 68.67 GB。画像入力用のmmproj GGUFと、投機的デコード用DFlyドラフトファイルも掲載されている。

## 実行条件

- モデルカードは、Hy4.1-flashと `--ple` に対応するllama.cppを実行環境として案内し、Engramファイルを各ビルドと一緒に渡す手順を示す。GPUに載せる重みの目安はビルドにより43.66～67.92 GBで、コンテキスト分の追加メモリが必要。EngramテーブルはSSD上のファイルとしてメモリマップする説明がある。各ファイルのサイズとGPUメモリ値は配布者の記載であり、手元環境での動作確認を示すものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- モデルカード掲載例では、Hugging Face Hub CLIでモデルGGUFとEngramファイルを取得し、`llama-cli -m <モデルGGUF> --ple <Engram GGUF> -p "Explain mixed-precision quantization." -ngl 99` の形式で起動する。画像入力には別途vision projectorを取得して `--mmproj` を指定する。評価表は配布者による報告で、AIME25は16回、GPQA-DiamondとLiveCodeBench v6は各3回、Terminal-Bench 2.1とDeepSWE 1.1は各1回の実行。後者2ベンチマークは単一実行では数タスク程度の差を確定しにくいとモデルカード自身が注記している。

## 変更履歴

- 2026-12-29: 初回登録
