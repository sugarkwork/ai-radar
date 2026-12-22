---
name: "Qwen3.8-27B GSQ-RCO GGUF"
genre: "model-serving"
url: "https://huggingface.co/ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF"
model: "ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF"
license: "apache-2.0"
downloads: 1305043
likes: 2614
created: "2026-08-28"
updated: "2026-09-02"
flags: ["unverified"]
risk_notes: "ライセンス欄はApache-2.0と表示される一方、本文では量子化重みはベースモデルQwen3.8-27Bのライセンスを継承すると説明している。適用される重みのライセンス条件はベースモデル側を含め要確認。記載された性能値は配布者の評価結果であり、独立再現は未確認。"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122239008457576869"]
fetched_at: "2026-12-21T18:01:48Z"
---

# Qwen3.8-27B GSQ-RCO GGUF

## 出来ること

- Qwen3.8-27Bの非一様量子化GGUFを利用できる。モデルカードでは各重みテンソルに個別の量子化形式を割り当てる方式を説明し、vision encoderとprojectorを含むmmprojファイルによる画像入力にも対応するとしている。配布者記載の評価ではIQ3_S（3.50 bpw、11.8 GB）はAIME25とLiveCodeBench v6でBF16ベースモデルと同じ値、GPQA-Diamondでは0.51ポイント低い。これらはモデルカード掲載の評価値で、独立再現は未確認。

## 目的・背景

- GSQでテンソルごとの低ビット量子化候補を作り、RCOで全体サイズ予算に応じた量子化形式をテンソル単位で選ぶと説明されている。配布者は標準GGUF形式を保ち、llama.cpp、Ollama、LM Studioで無改造利用できるとしている。

## 収録ファイル

- モデルカード記載の通常版はIQ2_XS（2.50 bpw、8.4 GB）、IQ2_S（2.75 bpw、9.3 GB）、IQ3_XXS（3.00 bpw、10.1 GB）、IQ3_S（3.50 bpw、11.8 GB）。画像利用向けのBF16 mmprojは0.9 GB。各量子化にはMTP付き版もある。

## 実行条件

- モデルカードはmacOS/Linux向けインストール手順、WindowsのWinGet手順、ソースビルド手順を掲載している。llama.cppの例ではIQ2_Sを指定してサーバーまたはCLIを起動する。画像入力には量子化GGUFに加えmmprojファイルが必要。機器ごとの必要メモリや実行性能はモデルカードから確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cppでの例: `llama serve -hf ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF:IQ2_S`。同じモデルカードに `llama cli -hf ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF:IQ2_S`、Ollamaの `ollama run hf.co/ISTA-DASLab/Qwen3.8-27B-GSQ-RCO-GGUF:IQ2_S`、およびvLLMのOpenAI互換APIへ画像URLを含むリクエストを送る例がある。手順の実行確認はしていない。

## 変更履歴

- 2026-12-22: 初回登録
