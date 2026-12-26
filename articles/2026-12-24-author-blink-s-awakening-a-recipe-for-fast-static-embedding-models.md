---
name: "Blink's Awakening: A Recipe for Fast Static Embedding Models"
genre: "article"
url: "https://arxiv.org/abs/2612.40504"
published: "2026-12-24"
flags: ["unverified"]
risk_notes: "性能や既存モデルを上回るという記述は論文著者の報告であり、独立に検証していない。論文の手順が実環境で再現できるかも未確認。"
type: "article"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/tulkenss/status/2136359592737255716"]
fetched_at: "2026-12-26T11:40:48.853021+00:00"
---

# Blink's Awakening: A Recipe for Fast Static Embedding Models

## テーマ

- 静的埋め込みモデル blink-8M、blink-multilingual-64M、blink-code-16M の学習レシピを扱う技術レポート。

## 著者の主張

- 著者らは、ドメイン別の貪欲トークナイザー、PCAとSIF重み付けを用いた教師埋め込みの初期化、Transformer教師からの蒸留、インバッチおよびドメイン一致のハードネガティブを使った対照学習、モデル平均化を共通のレシピとして説明している。各モデルが同規模の既存静的埋め込みを複数タスクで上回ったとも報告している。

## 裏取り・注意点

- arXivの一次資料でタイトル、著者、概要、提出日を確認。学習手順と性能は論文内の著者による記述で、独立実測や実装の再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ: https://arxiv.org/abs/2612.40504

## 変更履歴

- 2026-12-26: 初回登録
