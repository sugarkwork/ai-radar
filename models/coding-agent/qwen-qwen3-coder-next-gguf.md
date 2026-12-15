---
name: "Qwen3-Coder-Next-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/Qwen/Qwen3-Coder-Next-GGUF"
model: "Qwen/Qwen3-Coder-Next-GGUF"
license: "apache-2.0"
downloads: 65933
likes: 316
created: "2026-02-02"
updated: "2026-02-04"
flags: ["unverified"]
risk_notes: "投稿の「64GBでQ5_K_Mを完全GPUオフロード」は、公式カードに必要VRAMの実測値がなく裏付け未確認。量子化ファイルの記載サイズは56.7GBで、実行時メモリ全体や指定GPUでの動作は確認されていない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/ren_ai_coach/status/2127208404653601021"]
fetched_at: "2026-12-15T08:14:42.743132+00:00"
---

# Qwen3-Coder-Next-GGUF

## 出来ること

- Qwenは、コーディングエージェントやローカル開発向けのオープンウェイトモデルとして説明しています。総パラメータ数は80B、活性化パラメータ数は3Bで、ツール呼び出しにも対応するとしています。これらの性能・用途の説明は配布者の記述です。

## 目的・背景

- 長いタスクの推論、複雑なツール利用、実行失敗からの回復を想定したモデルとしてQwenが公開しています。コンテキスト長は標準で262,144トークンと記載されています。

## 収録ファイル

- GGUF量子化として、公式カード上でQ4_K_M 48.4GB、Q5_K_M 56.7GB、Q8_0 84.8GBなどを確認。投稿が挙げるQ5_K_Mの56.7GBはカードの表示と一致します。ファイルサイズは必要VRAMや実行可能なコンテキスト長の保証ではありません。

## 実行条件

- 公式カードにはllama.cpp、vLLM、SGLangなどでの利用例があります。llama.cppの案内ではmacOS/Linux向けインストールスクリプトとWindows向けWinGetが示されています。具体的なGPU別の必要VRAMは確認できませんでした。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- llama.cpp利用例：`winget install llama.cpp`（Windows）、または公式案内に従ってmacOS/Linuxへ導入後、`llama serve -hf Qwen/Qwen3-Coder-Next-GGUF:Q4_K_M`でローカルAPIサーバーを起動するか、`llama cli -hf Qwen/Qwen3-Coder-Next-GGUF:Q4_K_M`で端末から実行します。別の例として、モデルカードにはQ5_K_Mのダウンロードと`llama-cli`実行コマンドも掲載されています。実際の動作は検証していません。

## 変更履歴

- 2026-12-15: 初回登録
