---
name: "Sage-A1.5: From Long-Horizon Execution to Scientific Exploration with Capability Composition"
genre: "article"
url: "https://arxiv.org/abs/2610.28578"
published: "2026-10-20"
flags: ["unverified"]
risk_notes: "投稿はSage-S2.1-Flashとして紹介しているが、指定された出典はSage-A1.5の論文。投稿にあるSage-S2.1-Flashの規模、MITライセンス、ベンチマーク数値、推論コスト等はこの論文では裏付けられない。論文に記載された能力・評価は著者らの報告であり、独立実測ではない。"
type: "article"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/NFT_Chen/status/2122306643316859034"]
fetched_at: "2026-12-21T23:10:36.683350+00:00"
---

# Sage-A1.5: From Long-Horizon Execution to Scientific Exploration with Capability Composition

## テーマ

- Sage-A1.5の長期タスク実行における、サブエージェントへの作業委任と証拠に基づく検証・方針修正。

## 著者の主張

- 論文著者らは、Sage-A1.5を35B MoEエージェントモデルと説明し、複数のサブエージェントによる並列作業、結果の統合、進捗停滞や重要な中間結論の確認を行う仕組みを提示している。検証時には根拠のある事実、未解決の情報、裏付けのない推論、効果の薄い探索経路を見直し、次の行動を調整するという。ベンチマーク比較や科学研究事例も論文内で報告されている。

## 裏取り・注意点

- 論文本文は、オーケストレーションを「探索的構成」（同じ問いへの異なる仮説・手法を並列調査）と「構成的構成」（相補的な部分課題を並列処理して統合）に分けて説明する。また、サブエージェントに結果・自己評価・根拠・残課題を返させ、主エージェントが統合や追加調査に使う手順を記載している。検証の学習時には system prompt に `Verification protocol:enabled` を加える条件も述べる。これらは論文中の手法説明であり、ここではモデル配布物や実環境での再現性を確認していない。出典の論文はSage-A1.5を扱い、投稿が述べるSage-S2.1-Flashとは一致しない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv掲載の論文本文および書誌情報。提出日 2026-10-20。 https://arxiv.org/abs/2610.28578

## 変更履歴

- 2026-12-22: 初回登録
