---
name: "Dory2.0 4B: A Looped Language Model That Teaches Itself"
genre: "article"
url: "https://arxiv.org/abs/2612.47240"
published: "2026-12-29"
flags: ["unverified"]
risk_notes: "記載された性能値は論文著者らの評価結果であり、独立した再現確認は未実施。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/twryunosuke/status/2138783276601094191"]
fetched_at: "2027-01-01T12:26:50.715920+00:00"
---

# Dory2.0 4B: A Looped Language Model That Teaches Itself

## テーマ

- 4Bパラメータのループ型言語モデルDory2.0。共有の再帰ブロックをトークンごとに1〜4回適用し、ループ数に応じて推論計算量を変える設計を扱う。

## 著者の主張

- 論文の要旨では、13ベンチマークの平均スコアが1ループ時の43.3から4ループ時の58.6に上昇し、出力長は44%短縮したと報告。重みはBF16、NVFP4、GGUF形式で公開したとしている。これらは著者らの論文中の報告値。

## 裏取り・注意点

- arXiv掲載の論文要旨でモデル規模、共有再帰ブロック、ループ数、評価値、重み形式を確認。独立した再現結果は確認していないため、数値は論文著者らの評価として扱う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv論文ページ。提出日として2026年12月29日を掲載。

## 変更履歴

- 2027-01-01: 初回登録
