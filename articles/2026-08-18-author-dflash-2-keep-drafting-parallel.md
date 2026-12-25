---
name: "DFlash 2: Keep drafting parallel"
genre: "article"
url: "https://inco.ai/blog/dflash2/"
published: "2026-08-18"
flags: []
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
risk_notes: ""
sources: ["https://x.com/crazyMLguy/status/2136314371462844585"]
fetched_at: "2026-12-25T05:44:10.068233+00:00"
---

# DFlash 2: Keep drafting parallel

## テーマ

- DFlash 2は、候補トークンを並列生成し、隣接候補の経路選択と動的畳み込みを使って下書きの受理長を伸ばす投機的デコード手法。記事にはSGLang、vLLM、llama.cpp、Ollamaなどの実行設定例がある。

## 著者の主張

- 著者はQwen3.8-27Bで自己回帰デコード比2.7〜3.4倍のスループットを報告。SGLangの記述ではバッチサイズ1。検証時の棄却サンプリングで対象モデルの出力分布を保持すると説明している。Qwen3.5-4Bの5ベンチマークでは平均受理長5.97、DFlashは4.92と報告。

## 裏取り・注意点

- 記事で実行例と評価表を確認した。SGLang例はQwen/Qwen3.8-27Bにincoai/Qwen3.8-27B-DFlash2を指定し、DFLASHと下書きトークン数8を設定。vLLM例では投機設定にmethod=dflash、同ドラフトモデル、num_speculative_tokens=7を指定する。Ollama例はPR 17865のブランチを取得してビルドする手順。性能値は著者報告で、モデル・負荷・設定に依存する。実用・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Inco AI「DFlash 2: Keep drafting parallel」（2026-08-18）。https://inco.ai/blog/dflash2/

## 変更履歴

- 2026-12-25: 初回登録
