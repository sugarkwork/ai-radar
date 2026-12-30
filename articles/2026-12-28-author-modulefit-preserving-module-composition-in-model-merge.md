---
name: "ModuleFit: Preserving Module Composition in Model Merge"
genre: "article"
url: "https://arxiv.org/abs/2612.44671"
published: "2026-12-28"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2138277677727678918"]
fetched_at: "2026-12-30T16:19:41.924354+00:00"
---

# ModuleFit: Preserving Module Composition in Model Merge

## テーマ

- 異なる能力に特化した複数のモデルを、追加の共同学習を行わず単一モデルへ統合する手法「ModuleFit」の研究論文。

## 著者の主張

- 著者らは、各層で線形射影、attentionとFFNの各コンポーネント、層全体の順に出力を合わせる3段階の統合手法を提案している。論文のQwen3.5-9B実験では、6専門モデルの専門ベンチマーク平均が個別モデルの81.48%、重み平均の74.07%に対し、ModuleFitは80.61%。一般ベンチマーク平均はModuleFitが69.44%、ベースモデルが71.69%と報告されている。これらは論文著者による実験結果の報告。

## 裏取り・注意点

- 論文本文では、各専門家につき1,024件ある校正プロンプトから256件ずつ、計1,536件を使用し、Qwen3.5-9Bの統合に16基のA100 GPUで3.9時間かかったと記載。評価は専門ベンチマーク18件と一般ベンチマーク7件の平均。結果は著者らの実験報告であり、独立した再現や実用環境での検証は確認していない。論文はチャート課題での反復出力など既知の問題も挙げている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページと本文: https://arxiv.org/abs/2612.44671 ; https://arxiv.org/html/2612.44671v1

## 変更履歴

- 2026-12-30: 初回登録
