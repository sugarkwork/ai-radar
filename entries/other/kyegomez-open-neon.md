---
name: "Open-Neon"
genre: "other"
url: "https://github.com/kyegomez/Open-Neon"
repo: "kyegomez/Open-Neon"
license: "unknown"
stars: 249
language: "Python"
created: "2026-12-15"
updated: "2026-12-17"
forks: 26
open_issues: 1
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 16
size_kb: 643
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・アーキテクチャとGemini 4 Neonとの対応は未検証。ライセンスは確認できず、利用条件は不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/NFT_Chen/status/2137352525930197503"]
fetched_at: "2026-12-28T12:08:11.755083+00:00"
---

# Open-Neon

## 出来ること

- READMEでは、Sparse Mixture-of-Experts、Gemma 4由来と説明するハイブリッド注意機構、Attention Residuals、Multi-Token Predictionを組み合わせたPyTorch実装として紹介されている。学習損失の計算、画像・音声を含む任意のマルチモーダル入力、投機的デコードの例を掲載。これらの機能説明とGemini 4 Neonとの類似性はREADME上の記述であり、独立確認はしていない。

## 目的・背景

- 作者は、Gemini 4 Neonに関する公開情報とGemma 4研究を参考にした、研究志向のオープン実装と説明している。README自身も、モデルの正確なパラメータ数や層構成などは公開されていないと記載しており、この実装が実際のGemini 4 Neonの内部構造を再現することは確認されていない。

## 依存関係

- READMEにはPython 3.10以上、PyTorch 2.2以上のバッジがある。追加の依存パッケージや実行環境の詳細は、提示されたREADME本文からは確認できない。

## 実行条件

- README記載ではPython 3.10以上、PyTorch 2.2以上。実際の環境での動作は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のインストール例: `uv pip install open-neon`。基本例では `from open_neon import OpenNeon, NeonConfig` として `NeonConfig.small()` で設定し、`OpenNeon(config)` を作成。`model(x, targets=y)` の戻り値の `loss` に対して `backward()` を呼ぶ。画像・音声入力例では `config.use_multimodal = True` を設定して `model(input_ids, images=images, audio=audio)` を呼び、投機的デコード例では `model.eval()` の後 `model.speculative_draft(prompt, draft_len=5)` を呼ぶ。いずれもREADME掲載の使用例で、実行確認はしていない。

## 変更履歴

- 2026-12-28: 初回登録
