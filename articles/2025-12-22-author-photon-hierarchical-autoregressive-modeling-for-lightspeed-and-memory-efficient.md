---
name: "PHOTON: Hierarchical Autoregressive Modeling for Lightspeed and Memory-Efficient Language Generation"
genre: "article"
url: "https://arxiv.org/abs/2512.20687"
published: "2025-12-22"
flags: ["unverified"]
risk_notes: "スループットや品質に関する数値は論文著者の実験報告で、独立再現を示すものではありません。結果は論文記載のモデル・タスク・評価条件に依存します。"
type: "article"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/rS_alonewolf/status/2130301880605794600"]
fetched_at: "2027-01-02T02:28:55.122862+00:00"
---

# PHOTON: Hierarchical Autoregressive Modeling for Lightspeed and Memory-Efficient Language Generation

## テーマ

- PHOTONは、トークン列を逐次走査するTransformerに対し、複数解像度の潜在表現を階層的に扱う自己回帰言語モデルを提案する研究論文。

## 著者の主張

- 論文は、ボトムアップのエンコーダでトークンを低頻度の文脈状態へ圧縮し、軽量なトップダウンデコーダで細かな表現を並列に再構成する構成を説明する。再帰生成では最も粗い潜在ストリームのみを更新し、ボトムアップ再エンコードを省くとしている。著者らは、長文脈・複数クエリのタスクでスループットと品質のトレードオフに利点があり、メモリ単位あたりのスループットが最大10^3倍になると報告している。

## 裏取り・注意点

- arXivの一次資料で論文タイトル、著者、要旨および初回投稿日を確認。性能値は著者らの実験報告であり、独立した再現結果ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [arXiv:2512.20687](https://arxiv.org/abs/2512.20687)

## 変更履歴

- 2027-01-02: 初回登録
