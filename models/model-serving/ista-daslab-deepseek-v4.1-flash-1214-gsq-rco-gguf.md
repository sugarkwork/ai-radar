---
name: "DeepSeek-V4.1-Flash-1214 · GSQ-RCO GGUFs"
genre: "model-serving"
url: "https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF"
model: "ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF"
license: "mit"
downloads: 0
likes: 71
created: "2026-12-22"
updated: "2026-12-22"
flags: ["unverified"]
risk_notes: "モデルカードには言語対応の明記がなく、対応言語は不明。Strata利用時は単一GPU・VRAM 12 GBで動作すると記載されているが、llama.cpp単体での必要メモリ量やハードウェア別の実用性は確認できない。記載されたベンチマーク結果は配布者による評価で、EngramをBF16にした条件で実施され、同梱IQ4_NL版では再測定されていない。"
type: "model"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/ai_hakase_/status/2135584690224427265"]
fetched_at: "2026-12-23T06:50:44Z"
---

# DeepSeek-V4.1-Flash-1214 · GSQ-RCO GGUFs

## 出来ること

- DeepSeek-V4.1-Flash-1214のGGUF量子化モデルを配布。公式モデルカードではIQ1_S（1.50 bpw）、IQ1_M（1.75 bpw）、IQ2_XXS（2.00 bpw）の3種類が案内されている。各テンソルに異なる量子化形式を割り当てる構成で、画像入力用のvision projectorも別ファイルとして提供される。

## 目的・背景

- GSQでテンソルごとの低ビット量子化候補を作成し、RCOでサイズ予算に合わせた量子化形式をテンソル単位で割り当てる手法を使ったと配布者が説明している。配布者の評価では、AIME25、GPQA-Diamond、LiveCodeBench v6を使用。評価値は配布者による測定結果であり、独立した再測定ではない。

## 収録ファイル

- 各モデルは5分割のbackbone GGUFと、全ビルドで共通のEngramファイルから構成される。公式カード記載の合計サイズはIQ1_Sが214.44 GB、IQ1_Mが231.64 GB、IQ2_XXSが249.40 GB。Engramファイルは各ビルドで必要。画像入力用vision projector（BF16またはQ8_0）とDSpark draftも別途提供される。

## 実行条件

- モデルカードによると、DeepSeek-V4.1対応と`--ple`オプションを備えたllama.cppが必要。Strataを使う場合は単一GPU・VRAM 12 GBで各ビルドを実行できると配布者が記載している。EngramファイルはSSDに置くことが推奨されている。llama.cpp単体での必要メモリ量や、個別環境での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- Hugging Face CLIを導入し、例としてIQ1_Mの分割ファイルとEngramファイルを取得する。モデルカードの例：`hf download ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF --include "*IQ1_M*.gguf" "*Engram*" --local-dir .`。同じディレクトリで`llama-cli -m DeepSeek-V4.1-Flash-1214-GSQ-RCO-IQ1_M-00001-of-00005.gguf --ple DeepSeek-V4.1-Flash-1214-Engram-IQ4_NL.gguf -p "Explain mixed-precision quantization." -ngl 99`を実行する。画像入力ではvision projectorを取得して`llama-server`に`--mmproj`を追加する。これらは配布者の文書に記載された手順で、実用・再現性は独立確認していない。

## 変更履歴

- 2026-12-23: 初回登録
