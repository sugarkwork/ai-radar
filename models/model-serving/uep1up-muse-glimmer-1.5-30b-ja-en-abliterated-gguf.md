---
name: "Muse-Glimmer 1.5 30B JA-EN Abliterated GGUF"
genre: "model-serving"
url: "https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-GGUF"
model: "uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-GGUF"
license: "apache-2.0"
downloads: 158009
likes: 14
created: "2026-12-20"
updated: "2026-12-25"
flags: ["unverified"]
risk_notes: "VRAM・速度・拒否率などの測定値と品質評価は配布者の報告で、独立再現は未確認。READMEにある多言語対応の詳しい範囲は元モデルの一次資料で説明されておらず、配布者は日本語・英語と中国語の検証を記載している。"
type: "model"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/ren_ai_coach/status/2136974720771805564"]
fetched_at: "2027-01-02T00:31:48.310975+00:00"
---

# Muse-Glimmer 1.5 30B JA-EN Abliterated GGUF

## 出来ること

- MetaのMuse Glimmer 1.5 30Bをベースにした、画像入力対応のGGUF量子化モデル群。配布者は日本語・英語向けのabliterated派生版と説明し、複数の量子化ファイル、画像投影器、DFlash-2 drafterを同じ配布ページで提供している。Metaのモデルカードでは、元モデルを約29.6Bパラメータのモデルとし、テキスト・画像・動画入力、テキスト出力を記載している。

## 目的・背景

- 配布者は、異なるVRAM・共有メモリ環境でローカル推論するための量子化構成と実行例を提供している。配布者の表では、8GB GPU向け部分オフロードから、12GB GPU向けGSQ-RCO-IQ3_XXS、16GB以上向けの複数構成まで紹介されている。各構成の適合性や速度・品質に関する数値は配布者の測定・評価として扱う。

## 収録ファイル

- 配布ページにGGUFのGSQ-RCO系、QAT-Q4_K、Q4_K_M、Dyn-Q3_K_XL、Dyn-Q5_K_XL、Q6_K、Q8_0などの量子化版が列挙されている。任意の画像投影器としてQ8_0版とBF16版、DFlash-2用drafter、abliteration LoRA、再量子化用imatrixも記載。配布者はQ8_0本体を27.58 GiB、Q8_0画像投影器を1.91 GiB、BF16画像投影器を3.6 GiBと記載している。

## 実行条件

- 配布者の手順ではllama.cpp/llama-serverまたはStrataを使用する。GSQ-RCO GGUFはGGML_TYPE_Q2_0を含むため、配布ページは最新llama.cppまたはStrata v0.2.41以降（strata-glimmer 0.1.93以降）を要件としている。StrataのCUDA 13ビルドにはNVIDIA Driver 580以降が必要との記載があり、古いドライバー向けCUDA 12ビルドにも言及。必要メモリは量子化、コンテキスト長、画像投影器、DFlash-2、GPUオフロード設定で変わる。元モデルのMetaカードはApache 2.0を記載し、配布ページもApache 2.0と記載している。

対応言語: 配布者は日本語・英語を主対象とし、中国語（簡体字・繁体字）の検証も行ったと説明。Metaの元モデルカードは対応言語一覧を明示していないため、これを配布者の説明以上に一般化しない。（出典: https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-GGUF）
日本語対応: 配布者は日本語・英語の通常応答と思考モードを対象にした派生版と説明し、複数の日本語評価結果を掲載。日本語対応の独立確認は行っていない。（出典: https://huggingface.co/uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-GGUF）

## 使い方

- 配布元例（12GB GPU、GSQ-RCO-IQ3_XXS、テキスト専用）: `llama-server -hf uep1up/Muse-Glimmer-1.5-30B-JA-EN-Abliterated-GGUF:GSQ-RCO-IQ3_XXS --no-mmproj -ngl 999 -c 8192 -ctk q4_0 -ctv q4_0 --jinja -fa on`。配布元の8GB GPU例はQAT-Q4_Kで`-ngl 22 -c 4096 -ctk q4_0 -ctv q4_0 --jinja -fa on`。画像入力やDFlash-2を使う場合の追加引数と制約は配布ページのllama.cpp/Strata各手順を参照。

## 変更履歴

- 2027-01-02: 初回登録
