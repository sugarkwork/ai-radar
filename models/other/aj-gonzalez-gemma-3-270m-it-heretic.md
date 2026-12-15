---
name: "gemma-3-270m-it-heretic"
genre: "other"
url: "https://huggingface.co/AJ-Gonzalez/gemma-3-270m-it-heretic"
model: "AJ-Gonzalez/gemma-3-270m-it-heretic"
license: "gemma"
flags: ["unverified"]
risk_notes: "拒否率とKL divergenceの数値は配布者が記載した評価結果で、独立検証は未確認。評価は指定データセットと設定に基づく。モデルカードは270Mパラメータゆえの一貫性・推論能力の制限と、拒否機能を安全フィルターとして利用できないことを記載している。"
downloads: 1555
likes: 3
created: "2026-11-02"
updated: "2026-11-02"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/27_bishal/status/2126619658203853287"]
fetched_at: "2026-12-15T08:27:10.019543+00:00"
---

# gemma-3-270m-it-heretic

## 出来ること

- Gemma 3 270M ITを元に拒否動作を変更したテキスト生成モデル。モデルカードによると、Heretic 2.xのArbitrary-Rank AblationとTPEハイパーパラメータ探索で変更した。

## 目的・背景

- 配布者は、拒否を減らしつつ元モデルからのKL divergenceを抑える目的で調整したと説明している。モデルカード記載の評価では、harmful_behaviorsの100プロンプトで基底モデルbf16の拒否が97/100、本モデルが0/100、KL divergenceが0.1076。これは配布者による報告値で、独立実測ではない。

## 収録ファイル

- モデルカード記載: Transformers形式のbf16 `model.safetensors`（512 MB）、llama.cpp用Q4_0 GGUF（231 MB）、bf16 GGUF（518 MB）。ライセンスは基底モデルのGemma Terms of Useを継承すると記載。

## 実行条件

- モデルカードはllama.cppでの実行例と、Transformersでbf16として読み込む例を掲載。配布者は、Transformers 5.22でfloat32を使うと基底モデルと本モデルがテキストを生成しない場合があると記載している。実行環境での動作は未確認。

対応言語: モデルカードは英語のみと記載。（出典: https://huggingface.co/AJ-Gonzalez/gemma-3-270m-it-heretic）
日本語対応: モデルカードの記載では英語のみ。日本語対応は確認できない。（出典: https://huggingface.co/AJ-Gonzalez/gemma-3-270m-it-heretic）

## 使い方

- llama.cppの例: `llama-server -m gguf/gemma-3-270m-it-heretic-Q4_0.gguf -ngl 99 --port 8080`。Transformersの例では `AutoTokenizer.from_pretrained("AJ-Gonzalez/gemma-3-270m-it-heretic")` と `AutoModelForCausalLM.from_pretrained(..., dtype=torch.bfloat16)` で読み込み、チャットテンプレートを適用して生成する。詳細なコードは配布元モデルカードを参照。

## 変更履歴

- 2026-12-15: 初回登録
