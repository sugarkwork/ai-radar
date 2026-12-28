---
name: "Ant Group's inclusionAI releases Uni-Merge toolkit and merged Qwen checkpoints"
genre: "article"
url: "https://vibecoding.inc/articles/ant-groups-inclusionai-releases-uni-merge-toolkit-and-merged-qwen-checkpoints"
published: "2026-12-28"
flags: ["unverified"]
risk_notes: "記事中のベンチマーク結果はinclusionAIによる報告で、独立検証済みの実測結果ではない。記事ページの本文を直接取得できず、検索結果に表示された記事情報と公式のGitHub README・Hugging Faceモデルカードを照合した。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/h_a_t_a_r_a_k_e/status/2137400194602066093"]
fetched_at: "2026-12-28T16:59:06.848352+00:00"
---

# Ant Group's inclusionAI releases Uni-Merge toolkit and merged Qwen checkpoints

## テーマ

- inclusionAIが公開した、複数の専門モデルを再学習なしで統合するUni-Mergeと、Qwenを土台にしたマージ済みチェックポイントを紹介する記事。

## 著者の主張

- 記事は、Uni-Mergeの手法と複数のQwen派生チェックポイント、評価結果を紹介している。公式モデルカードでは、Qwen4-35B-A3Bを土台に10種の専門モデルを統合したチェックポイントについて、All-19平均が75.13から77.64へ上がったとinclusionAIが報告している。これは公開者側のベンチマーク報告であり、独立評価の結果ではない。

## 裏取り・注意点

- 公式GitHub READMEはUni-MergeをLLM・MLLM向けのtraining-freeモデル統合ツールとして説明し、公式モデルカードにはチェックポイントの構成、推論例、評価条件とスコアが掲載されている。数値はinclusionAIの報告として区別し、記事にある説明を独立した実機検証や第三者評価とみなさない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vibecoding.inc/articles/ant-groups-inclusionai-releases-uni-merge-toolkit-and-merged-qwen-checkpoints
公式README: https://github.com/inclusionAI/Uni-merge
公式モデルカード: https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1

## 変更履歴

- 2026-12-28: 初回登録
