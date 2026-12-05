---
name: "Memorilla: Latent Semantic Memory for LLMs"
genre: "article"
url: "https://arxiv.org/abs/2610.21375"
published: "2026-10-15"
flags: ["unverified"]
risk_notes: "論文中のベンチマーク結果は著者らの報告であり、ここでは独立に再現していない。公式READMEの実行条件はLinux、CUDA GPU、Python 3.11で、レシピはNVIDIA H100 80GBで実施と記載されている。投稿文のAMD Strix Halo移植は別リポジトリの事例で、本記事の対象・公式READMEの対応環境としては確認していない。"
type: "article"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/ai_hakase_/status/2120731824179605742"]
fetched_at: "2026-12-05T11:23:43.693632+00:00"
---

# Memorilla: Latent Semantic Memory for LLMs

## テーマ

- Memorillaは、文書群を再利用可能な埋め込みとして保持し、質問ごとに必要な情報を固定数のメモリトークンとして凍結LLMの入力埋め込み空間へ渡すメモリ方式。論文は、長い履歴や文書を扱う際のコンテキスト長の制約を扱う。

## 著者の主張

- 著者らは16個のメモリトークンを使い、8つのベンチマークのうち5つでMem0やMemoRAGなどの比較対象を上回ったと報告。FactKGでは正解率84.33%（フルコンテキスト推論は80.43%）、TextWorldでは平均成功率24.2%（全履歴を入力する方式は18.6%）と記載している。これらは論文での著者報告。

## 裏取り・注意点

- 論文は評価結果を示す研究資料で、独立した再現確認は行っていない。利用手順と環境条件は対象記事である論文を参照すること。別途確認した公式READMEはLinux、CUDA GPU、Python 3.11を必要条件とし、レシピはNVIDIA H100 80GBで実行したとしている。投稿にあるAMD Strix Halo移植例は別の投稿者による別リポジトリであり、本論文や公式実装の対応環境を示す根拠にはしていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 論文（公開日・要旨・版履歴・手法と著者報告）：https://arxiv.org/abs/2610.21375
公式リポジトリREADME（実行条件・導入と評価手順・ライセンス）：https://github.com/snap-stanford/memorilla

## 変更履歴

- 2026-12-05: 初回登録
