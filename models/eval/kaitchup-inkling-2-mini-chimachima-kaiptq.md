---
name: "Inkling-2-Mini-chimachima-kaiPTQ"
genre: "eval"
url: "https://huggingface.co/kaitchup/Inkling-2-Mini-chimachima-kaiPTQ"
model: "kaitchup/Inkling-2-Mini-chimachima-kaiPTQ"
license: "apache-2.0"
downloads: 12507
likes: 14
created: "2026-11-23"
updated: "2026-12-04"
flags: ["unverified"]
risk_notes: "評価値はモデル作者による報告で、独立評価ではない。GPQA Diamondは各質問2回、EvalScope 1.15.0・seed 42などページ記載の条件による結果で、作者自身が多くの差は実行間のばらつきの範囲と注記している。実用時の性能は利用環境で未確認。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/bnjmn_marie/status/2126371842541965727"]
fetched_at: "2026-12-15T08:31:25.597054+00:00"
---

# Inkling-2-Mini-chimachima-kaiPTQ

## 出来ること

- Thinking MachinesのInkling 2 Miniを低ビット量子化した複数のチェックポイントを提供する。モデル作者は、自然文・コードの評価で19個の他社量子化チェックポイントとBF16を比較したほか、別途GPQA Diamondの結果も掲載している。ページ記載の評価結果であり、独立評価ではない。

## 目的・背景

- 作者の説明では、chimachimaは主にエキスパート重みをkaiPTQのtrellis codeで再エンコードし、残りには作者自身やUnslothの既存GGUFを使用している。llama.cppで使うチェックポイントとして、作者は別のdondonモデルを案内している。

## 収録ファイル

- ページにはQ1_0_XS、Q1_0_S、Q2_K_XXS、Q2_K_XS、Q2_K_S、Q3_K_S、Q3_K_Mのチェックポイントが掲載されている。vision encoder（mmproj-BF16.gguf）とDSpark drafter（dspark-Inkling-2-Mini-Q8_0.gguf）も別ファイルとして含まれるが、ページ記載時点でkaiLLMとは未対応。

## 実行条件

- 作者はkaiLLMのmain branchを導入してファイルを選ぶ手順を掲載している。Q1_0_XSとQ1_0_SにはkaiLLM main branchの2026年12月3日以降が必要と記載。ページにはvLLMやllama.cppなどから使う手順もある。必要な計算資源や各環境での動作は、ここにある記載だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- kaiLLMをインストールし、チェックポイントを指定して起動する例：`kaillm serve kaitchup/Inkling-2-Mini-chimachima-kaiPTQ:Inkling-2-Mini-chimachima-kaiPTQ-Q2_K_XS.gguf`。このほか、ページの「Use this model」欄にllama.cpp、vLLM、Ollama等の手順が掲載されている。

## 変更履歴

- 2026-12-15: 初回登録
