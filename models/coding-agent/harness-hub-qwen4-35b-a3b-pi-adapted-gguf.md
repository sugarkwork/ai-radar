---
name: "Qwen4-35B-A3B-pi-adapted-GGUF"
genre: "coding-agent"
url: "https://huggingface.co/harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF"
model: "harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF"
license: "apache-2.0"
flags: ["unverified"]
risk_notes: "掲載スコアはBF16版をvLLMで評価した著者報告。配布GGUFのllama.cpp上での再評価は未実施。Q8_0量子化によって結果が変わる可能性がある。"
downloads: 3774
likes: 15
created: "2026-12-18"
updated: "2026-12-19"
type: "model"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/OLDPANN/status/2134564592177025410"]
fetched_at: "2026-12-21T06:57:51Z"
---

# Qwen4-35B-A3B-pi-adapted-GGUF

## 出来ること

- Piコーディングエージェント向けのLoRAをQwen4-35B-A3Bのベース重みにマージした、llama.cpp用のテキストモデル。low・high・xhighで同じ重みを使える。著者のBF16評価ではSWE-bench Pro Hardのhighでベースと同じ69.3%を記録し、ベースのlow比で成功試行当たりの出力トークンが21%少なかった。GGUF自体の測定値ではない。

## 目的・背景

- Piの複数の推論設定で共通利用できるLoRAを学習し、解答性能を維持しながら出力トークンを削減することを目指す。作者の技術記事とアダプターカードに学習・評価の詳細がある。

## 収録ファイル

- Qwen4-35B-A3B-pi-adapted-Q8_0.gguf（60 GB）とQwen4-35B-A3B-pi-adapted-lora-F16.gguf（13.8 MB）。前者はマージ済み、後者は単独のLoRA。マージ済みモデルにLoRAを重ねて適用しない。vision towerは含まれない。

## 実行条件

- Qwen4の構造と埋め込みチャットテンプレートに対応するllama.cppが必要。変換にはコミット8142a9c76663bf117b3583eea5c25f170f9e47f6を使用。256kコンテキストの起動例では重み以外にコンテキスト用メモリも必要。最低ハードウェア要件はカードに明記されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 配布元のマージ済みモデル起動例
```sh
llama serve -hf harness-hub/Qwen4-35B-A3B-pi-adapted-GGUF:Q8_0 -c 262144 --jinja --alias qwen4-pi --chat-template-kwargs '{"reasoning_effort": "high"}'
```
reasoning_effortはlow、high、xhighから選択する。Piを接続する例
```sh
pi install git:github.com/huggingface/pi-llama
pi --model llama-cpp/qwen4-pi
```

## 変更履歴

- 2026-12-22: 初回登録
