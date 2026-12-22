---
name: "A Better Harness Can Unlock Smaller Models"
genre: "article"
url: "https://huggingface.co/blog/adaptionlabs/a-better-harness-can-unlock-smaller-models"
published: "2026-12-17"
flags: ["unverified"]
risk_notes: "数値は著者の報告。小規模比較の結果を他の業務に一般化できるかは不明。Hugging Face の Community Article として掲載されている。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/KOF97AI/status/2134867898384760867"]
fetched_at: "2026-12-21T07:22:21.561612+00:00"
---

# A Better Harness Can Unlock Smaller Models

## テーマ

- エージェントの実行環境（ハーネス）による精度と入力トークン効率の改善。

## 著者の主張

- ファイル読み取り量の制限、対処可能なツールエラーの返却、コンテキスト圧縮時の重要状態の保持、終了前の成果物検証を導入。著者によると、Harvey LAB の未使用140課題で Qwen3.6-27B の基準単位の合格率が重み変更なしで67.10%から85.92%に改善。追加学習後は88.03%。小規模比較では Prime Agent 比で入力トークンを54%削減したと報告する。

## 裏取り・注意点

- 改善方法と数値は記事本文で確認。独立再現は未確認。比較対象の課題規模が異なるため、140課題の結果と小規模比較を区別する必要がある。Gemini と Claude の結果は著者も参考傾向としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Adaption Labs の Dhruv Naik、Sudip Roy による Hugging Face Community Article。2026年12月17日公開。

## 変更履歴

- 2026-12-22: 初回登録
