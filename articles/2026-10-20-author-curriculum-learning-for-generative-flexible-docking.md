---
name: "Curriculum Learning for Generative Flexible Docking"
genre: "article"
url: "https://arxiv.org/abs/2610.28145"
published: "2026-10-20"
flags: ["unverified"]
risk_notes: "性能値は論文著者によるベンチマーク報告です。独立した再現確認はしていません。"
type: "article"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/peter_xie3/status/2124871261297729849"]
fetched_at: "2026-12-27T14:23:58.002878+00:00"
---

# Curriculum Learning for Generative Flexible Docking

## テーマ

- タンパク質のapo構造とリガンドのSMILES文字列から、タンパク質とリガンドの結合後の配置を同時に予測する柔軟ドッキングを扱う。apoからholoへの大きな構造変化を含む例を、学習中に段階的に取り入れるカリキュラム学習を提案している。

## 著者の主張

- 著者らは線形ペーシング関数を用いて既存手法を強化したと報告している。PDBBind ESMFold apoベンチマークで、緩和処理と信頼度に基づくポーズ選択を行ったGCLDockは、リガンドRMSD 2 Å未満のtop-1成功率46.52%、PoseBusters妥当性も条件に加えた場合は40.26%を達成し、既存ベースラインを上回ったとしている。これらは論文中の著者報告である。

## 裏取り・注意点

- arXivの論文ページで題名、著者、要旨、投稿日を確認した。ベンチマークの性能値は、論文に記載されたデータセット、緩和処理、ポーズ選択条件での著者報告であり、独立実測として確認した値ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- arXiv:2610.28145, “Curriculum Learning for Generative Flexible Docking” — https://arxiv.org/abs/2610.28145

## 変更履歴

- 2026-12-27: 初回登録
