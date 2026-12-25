---
name: "Qwen4-35B-A3B Tegiwa-JA uncensored"
genre: "coding-agent"
url: "https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored"
model: "rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored"
license: "apache-2.0"
downloads: 85
likes: 0
created: "2026-12-12"
updated: "2026-12-16"
flags: ["unverified"]
risk_notes: "効果とベンチマーク値は作者が記載した評価結果で、独立検証ではない。BigCodeBench-Hard、IFEval、HLEは各テスト1回の実行で、元モデルとの差を示せなかったと作者が記載。評価条件や限界はモデルカードを参照。"
type: "model"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/rS_alonewolf/status/2133160459666665503"]
fetched_at: "2026-12-25T23:26:27Z"
---

# Qwen4-35B-A3B Tegiwa-JA uncensored

## 出来ること

- Qwen4-35B-A3Bを基にした日本語向けテキスト生成モデル。モデルカードには、日本語回答の外国語混入低減、thinking token削減、拒否応答の変化が作者の評価結果として記載されている。コード・エージェント課題とツール呼び出し評価も掲載されているが、モデルカードの記載値であり独立実測ではない。

## 目的・背景

- 作者は、元モデルの日本語回答に含まれる外国語テキストを減らし、thinking tokenを抑える目的で、拒否方向を除いたL4-35にLoRAを追加学習したと説明している。

## 収録ファイル

- 本体リポジトリはBF16重み。作者のモデルカードからUD-Q8_K_XL／UD-Q4_K_XL GGUF版とNVFP4 Basalt版へのリンクを確認。GGUFカードにはUD-Q4_K_XLがllama.cppにも対応すると記載。

## 実行条件

- 作者の評価環境はRTX 5090（VRAM 32 GB）、Ryzen 9 9950X3D、DDR5 128 GB、Ubuntu 26.04.1 LTS。評価にはStrataの研究ビルド0.2.25、context 256K、fp16 KV cache、MTP有効を使用したと記載。これは作者の評価条件であり、一般的な最低要件を示すものではない。

対応言語: 日本語と英語の記載あり。作者は日本語プロンプト評価を掲載。対応言語全体を網羅した言語一覧は確認できず。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored）
日本語対応: 日本語入力・出力を想定したモデルとして作者が説明し、日本語プロンプト97件で評価したと記載。一般的な日本語性能を独立に確認したものではない。（出典: https://huggingface.co/rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored）

## 使い方

- モデルカードの手順は、`hf download rSalone/Qwen4-35B-A3B-Tegiwa-JA-uncensored --local-dir tegiwa-bf16`で取得し、llama.cppの`convert_hf_to_gguf.py`を使ってBF16 GGUFへ変換する方法。作者はllama.cpp（de96f03）で変換・実行確認したと記載。すぐに使う場合はリンク先のGGUFまたはNVFP4-Basalt版を利用する案内がある。GGUFカードにはllama.cpp、Ollama等での起動例も掲載。

## 変更履歴

- 2026-12-25: 初回登録
