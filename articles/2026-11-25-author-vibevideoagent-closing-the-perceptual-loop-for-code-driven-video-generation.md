---
name: "VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation"
genre: "agent-framework"
url: "https://arxiv.org/abs/2611.34237"
published: "2026-11-25"
flags: ["unverified"]
risk_notes: "品質スコアは著者報告で、論文では固定された知覚モデルと2つのAI評価器を使用。独立した人手評価による一般的な有効性は確認できていない。GitHub READMEの現行要件はWindows非対応（WSL2利用）で、投稿文の「Windows users need WSL2」という説明と整合する。"
type: "article"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/cutetoxicguy/status/2126051617736966454"]
fetched_at: "2026-12-31T14:23:32.522051+00:00"
---

# VibeVideoAgent: Closing the Perceptual Loop for Code-Driven Video Generation

## テーマ

- コードで動画を制作するコーディングエージェントに、制作途中の映像・音声を確認して修正するための知覚フィードバックを加える研究。

## 著者の主張

- 著者らは、マルチモーダル知覚をコーディング用コンテキストから分離し、時刻や領域に結び付いた短いFindingを返す枠組みを提案している。制作では要件を引用した計画を作り、リスクの高い判断を小さなプレビューで確認してから組み立て、問題箇所を修正し、新しいレンダーで再確認する。論文はVibeVideoBenchの239課題で、Claude Opus 5.5、GPT-6 Astra、Claude Sonnet 5.5の知覚品質平均がそれぞれ4.03から4.43、4.03から4.27、3.97から4.10に上がったと報告する。これらは著者らの評価結果である。

## 裏取り・注意点

- arXiv本文で提案手法、段階的な制作手順、239課題の評価値を確認。公式GitHub READMEではClaude CodeとCodex向けのMCPツール、プレビュー確認と修正後の比較手順、対応するレンダリング系、Python 3.11+・FFmpeg/ffprobe・意味的検査用Gemini APIキーを確認した。READMEはLinuxを完全対応、macOSを対応、Windowsを非対応としてWSL2利用を案内している。論文の数値は著者報告であり、ベンチマーク評価の独立性や実制作での再現性には限界がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（arXiv）: https://arxiv.org/abs/2611.34237
公式README: https://github.com/Kling-Keye/VibeVideoAgent

## 変更履歴

- 2026-12-31: 初回登録
