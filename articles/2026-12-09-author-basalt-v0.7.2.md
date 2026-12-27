---
name: "Basalt v0.7.2のコミュニティ実行報告と設定・性能比較"
genre: "article"
url: "https://reddit.com/r/LocalLLaMA/comments/1ygmkv4/basalt_72_improved_performance_quite_a_bit_for_me"
published: "2026-12-09"
flags: ["unverified"]
risk_notes: "unverified。投稿内の測定値や性能差は投稿者らの自己申告で、独立した再現確認はない。公式コミュニティページは開けたが、run-334の個別データは今回確認できなかったため、RTX 5070 Tiの報告内容との照合は未確認。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/ai_hakase_/status/2131147955121897777"]
fetched_at: "2026-12-27T23:20:27.313962+00:00"
---

# Basalt v0.7.2のコミュニティ実行報告と設定・性能比較

## テーマ

- Basalt v0.7.0とv0.7.2の性能比較、および異なるGPU・メモリ構成でのコミュニティ実行報告。

## 著者の主張

- 投稿者はRTX 5080 16GBとQwen4-35B-A3B-NVFP4で、HumanEval 164問を2回実行した際のdecode速度を約220 tok/sから約283 tok/sへ、標準40問の結果を189 tok/sから275 tok/sへ更新したと報告。コメントにはRTX 5070 Tiでの設定例と測定値も記載されている。これらは投稿者・コメント参加者の報告であり、独立実測ではない。

## 裏取り・注意点

- 公式Basaltコミュニティページは、同一プリセットでユーザー環境の実行結果を比較する場であり、runデータは公式リポジトリ内のdocs/community/runsに置かれると説明している。今回run-334の個別記録は確認できなかった。記事内の設定・数値の再現性や一般化可能性は未確認で、ハードウェア、モデル、実行条件に依存する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Reddit投稿: https://www.reddit.com/r/LocalLLaMA/comments/1ygmkv4/basalt_72_improved_performance_quite_a_bit_for_me/\nBasalt公式コミュニティページ: https://basaltllm.com/community/

## 変更履歴

- 2026-12-27: 初回登録
