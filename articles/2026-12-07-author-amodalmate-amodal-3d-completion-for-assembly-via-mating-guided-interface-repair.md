---
name: "AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair"
genre: "article"
url: "https://arxiv.org/abs/2612.10420"
published: "2026-12-07"
flags: ["unverified"]
risk_notes: "手法と性能は論文著者の報告。独立した実機での動作確認や再現性は未確認。論文記載の前提は単一の較正画像、可視部・遮蔽物マスク、相手部品の完全なメッシュ形状など。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130890251178836158"]
fetched_at: "2026-12-28T04:46:12.625916+00:00"
---

# AmodalMate: Amodal 3D Completion for Assembly via Mating-Guided Interface Repair

## テーマ

- 画像で一部が隠れた機械部品を3D補完し、既知の相手部品と組み立て可能な形状にする研究。

## 著者の主張

- 論文では、2Dの遮蔽補完と画像からの3D生成で候補形状を作り、相手部品との比較で接合部の欠落・寸法違い・位置ずれ・形状異常を診断すると説明している。修正は形状プログラムとして実行し、試行組立と可視形状の確認で検証する。解決済みの修正手順を再利用可能なスキルライブラリに保存し、モデル重みを更新せず別部品に適応する構成。著者らはFusion 360 Gallery Assembly Datasetから構成した100組の部品ペアで、比較対象の手法より再構成品質と組立成功率が向上し、部品間の食い込みがほぼなくなったと報告している。

## 裏取り・注意点

- 論文本文には手法、処理段階、評価プロトコル、100組のベンチマーク条件が記載されている。入力条件として、単一の較正画像、可視部マスクと遮蔽物マスク、相手部品の完全なメッシュ形状を定義している。実験では凍結した2D補完・TRELLIS.2とGPT-6 Astraを使用したと記載。結果は論文著者による評価報告であり、独立再現や実機での動作は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文要旨・本文（方法、実験条件、結果）：https://arxiv.org/html/2612.10420v1
arXiv書誌情報・公開日：https://arxiv.org/abs/2612.10420
著者のプロジェクトページ：https://huanngzhe.github.io/AmodalMate/

## 変更履歴

- 2026-12-28: 初回登録
