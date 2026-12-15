---
name: "HauhauCS Gemma4-12B QAT Uncensored Balanced"
genre: "other"
url: "https://huggingface.co/HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced"
model: "HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced"
license: "gemma"
downloads: 819226
likes: 666
created: "2026-06-22"
updated: "2026-06-25"
flags: ["unverified"]
risk_notes: "「拒否0/465」、約60%高速化、品質への影響なし等は配布者の報告であり、独立検証されていない。Q4_K_Mの単体実行には約6.9 GBのモデルファイルが掲載されているが、必要な実機性能・メモリ条件は明記なし。READMEの対応言語メタデータは英語のみだが、それだけでは日本語の可否を確定できない。"
type: "model"
added: "2026-12-15"
first_seen: "2026-12-15"
sources: ["https://x.com/NFT_Chen/status/2121315359525617857"]
fetched_at: "2026-12-15T07:07:23.147078+00:00"
---

# HauhauCS Gemma4-12B QAT Uncensored Balanced

## 出来ること

- 配布者は本モデルをGoogle Gemma 4 12Bを基にしたQAT・GGUF形式の調整モデルと説明し、テキスト生成に加えてmmprojファイルを併用した画像入力に対応すると記載。llama.cpp、vLLMなどでの利用例がある。配布者は拒否ベンチマーク結果や速度向上を報告しているが、独立した実測結果ではない。

## 目的・背景

- 配布者の説明では、Gemma 4の能力を保ちつつ拒否応答を減らすことを意図したモデル。0/465拒否などの数値は配布者による自動・手動ベンチマークの主張で、評価条件の詳細や第三者による再現は確認できていない。

## 収録ファイル

- 配布ページにはQ4_K_Mテキストモデル（約6.9 GB）、画像入力用mmproj BF16（168 MB）、MTPドラフトヘッド（242 MB）が掲載されている。ライセンス表記はgemma。Gemma 4の利用条件はGoogleのGemma 4ライセンスに従う。

## 実行条件

- 配布ページにllama.cpp、vLLM、Ollama、LM Studio、Jan等の利用例がある。Q4_K_Mモデルのサイズは約6.9 GB（ページ上のモデルサイズ表示は7.38 GB）。必要RAM/VRAM、CPU/GPU要件は明示されていない。READMEのlanguageメタデータはenのみで、日本語対応は資料から確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明。モデルカードのlanguageメタデータには英語のみが記載されており、日本語の対応可否を明示した記述は確認できない。（出典: https://huggingface.co/HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced/raw/main/README.md）

## 使い方

- 配布ページ記載のllama.cpp例（macOS/Linux）: `curl -LsSf https://llama.app/install.sh | sh` の後、`llama serve -hf HauhauCS/Gemma4-12B-QAT-Uncensored-HauhauCS-Balanced:Q4_K_M` でローカルサーバーを起動。Windowsでは `winget install llama.cpp` の後、同じ `llama serve -hf ...:Q4_K_M` コマンドを実行。画像入力時はモデルに加えてmmprojを指定する。推奨設定としてtemperature 0.6、top_k 64、top_p 0.9、min_p 0.05、repeat_penalty 1.1が記載されている。いずれも配布ページの手順であり、ここでは実用・再現性を確認していない。

## 変更履歴

- 2026-12-15: 初回登録
