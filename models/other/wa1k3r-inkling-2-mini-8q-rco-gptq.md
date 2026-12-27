---
name: "Inkling-2-Mini 8Q RCO-GPTQ"
genre: "other"
url: "https://huggingface.co/Wa1k3r/Inkling-2-Mini-8Q-RCO-GPTQ"
model: "Wa1k3r/Inkling-2-Mini-8Q-RCO-GPTQ"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "性能・精度・長文脈での検索結果は配布者による特定環境での測定報告であり、独立実測ではありません。一般的なハードウェアでの再現性や実用上の効果は未確認です。公式ページはllama.cpp等の利用例も掲載していますが、このファイルは通常のllama.cppビルドでは非対応と明記されています。対応言語は英語タグ以外に明確な一次資料の記載を確認できず、日本語対応は不明です。"
downloads: 5629
likes: 3
created: "2026-11-22"
updated: "2026-12-16"
type: "model"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2125092807505276937"]
fetched_at: "2026-12-27T22:14:24Z"
---

# Inkling-2-Mini 8Q RCO-GPTQ

## 出来ること

- Inkling-2-MiniをGGUF形式に格納したテキスト生成モデル。配布ページによると、LexiEngine（Vulkan）で利用でき、モデル内蔵のdraft headによる投機的デコードにも対応します。配布者は24GB GPUで最大524,288トークンのコンテキストを設定できると説明しています。

## 目的・背景

- 配布者は、元モデルの専門家重みを公開時のNVFP4形式のまま保持し、attention行列などを8-bit化することでファイルサイズを抑え、24GB GPUで長いコンテキストを扱う狙いだと説明しています。これは配布者による作成方法と目的の説明です。

## 収録ファイル

- モデルファイルはInkling-2-Mini-8Q-RCO-GPTQ.gguf（18,263,767,520 bytes）。配布ページにSHA-256値と、専門家重み・attention行列・draft headの格納方法が記載されています。モデルファイルはApache-2.0とされています。

## 実行条件

- 配布ページはLexiEngineのVulkan実行を案内し、24GB GPUで最大524,288トークンと説明しています。通常の公式llama.cppビルドは内蔵draft head等を含むこのファイルを読み込めないと同ページに記載されています。GPUや環境ごとの互換性・性能は個別確認が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布ページの例では、LexiSuiteのPanelのmodelsフォルダにGGUFを置き、24GBカードでインスタンスを作成してコンテキスト長を設定します。シェルからは `lexi-engine --backend vulkan -m Inkling-2-Mini-8Q-RCO-GPTQ.gguf -c 524288 --host 127.0.0.1 --port 8080` として起動する例が示されています。

## 変更履歴

- 2026-12-27: 初回登録
