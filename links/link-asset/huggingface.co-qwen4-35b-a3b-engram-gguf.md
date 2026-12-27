---
name: "Qwen4-35B-A3B Engram GGUF配布"
genre: "link-asset"
url: "https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main/engram"
pricing: "free"
pricing_detail: "Hugging Face上でファイルを公開。料金の記載は確認できず。利用許諾条件は不明。"
signup_required: false
flags: ["unverified"]
risk_notes: "独立した実機検証は未確認。配布素材の利用許諾条件はこの配布ページとREADMEから確認できなかったため不明。投稿者が報告したSSD読み込み速度や環境での動作は独立実測ではない。"
type: "link"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/mapte_fireball/status/2131958766660624862"]
fetched_at: "2026-12-27T06:38:00.843028+00:00"
---

# Qwen4-35B-A3B Engram GGUF配布

## 目的

- Qwen4-35B-A3Bのper-layer n-gram embedding table（Engram）を、BF16、Q8_0、Q5_1、IQ4_NLの精度で配布する。

## 何ができるか

- 配布READMEは、llama.cppの対応ビルドで--pleにEngramファイルを指定する方法と、set_split.pyでGGUFの分割番号を設定して既存モデルのテーブルを手動で置き換える方法を説明している。READMEによるとBF16は40.96 GB、Q8_0は21.76 GB、Q5_1は15.36 GB、IQ4_NLは11.52 GB。投稿者は自身の環境でBF16版をSSDから約40 MB/sで読み込んだと報告しているが、独立確認はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 対象: engram/内のQwen4-35B-A3BのGGUFテーブル配布ファイル。Apache License 2.0。リポジトリのLICENSEファイルとモデルページの表示で確認。第三者の構成要素に個別条件がある場合、その条件までこの確認からは確定できない。原文: “Apache License / Version 2.0, January 2004” (LICENSE); “License: apache-2.0” (モデルページ)。fetched_at: 2026-12-27（出典: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/LICENSE）
商用利用: 対象: 上記ライセンスが適用される配布物。Apache 2.0はWorkの使用・複製・派生物作成・頒布を許諾し、商用利用を排除していない。作品での利用とモデルファイル自体の再配布は別で、再配布時はライセンスの写し、変更ファイルの変更通知、該当する著作権等の表示保持などが必要。第三者素材・データの権利条件はこのLICENSEから推定しない。原文: “reproduce, prepare Derivative Works of … and distribute”; “You must give any other recipients … a copy of this License”. fetched_at: 2026-12-27（出典: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/LICENSE）
クレジット表記: 対象: Apache 2.0の条件で配布するWorkまたは派生物。別個のクレジット掲載義務はLICENSEの確認範囲では明記されていない。一方、再配布では著作権・特許・商標・帰属表示の保持が条件となり、配布物にNOTICEが含まれる場合は該当するNOTICE表示を指定場所に含める必要がある。ライセンス文の同梱はクレジット掲載とは別の条件。配布ページのファイル一覧ではLICENSEを確認したが、engram/内に独立したNOTICEファイルは確認できない。fetched_at: 2026-12-27（出典: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/LICENSE）
対応ファイル形式: GGUF table files named .gguf_file; README describes use as the second GGUF shard or via llama.cpp --ple. Exact extension examples are Qwen4-35B-A3B-engram-BF16.gguf_file, Qwen4-35B-A3B-engram-Q8_0.gguf_file, Qwen4-35B-A3B-engram-Q5_1.gguf_file, and Qwen4-35B-A3B-engram-IQ4_NL.gguf_file.（出典: https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/engram/README.md）

## 料金

- 配布ページで料金の記載は確認できず。

## 登録の要否

- 配布ページの閲覧とファイルの案内にアカウント登録が必要との記載は確認できず。

## 変更履歴

- 2026-12-27: 初回登録
