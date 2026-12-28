---
name: "SWE-PreTrain: 22.8MモデルによるSWE-benchタスク解決"
genre: "article"
url: "https://wenhaochai.com/blogs/swe-pretrain.html"
published: "2026-12-06"
flags: ["unverified"]
risk_notes: "性能値や実験結果は記事中の著者報告であり、独立した再現・実測は確認していない。記事の手順や実用性の再現性も未確認。"
type: "article"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/ai_hakase_/status/2130516291823759392"]
fetched_at: "2026-12-28T20:31:21.415235+00:00"
---

# SWE-PreTrain: 22.8MモデルによるSWE-benchタスク解決

## テーマ

- コーディングエージェントの軌跡だけを使った事前学習と、ツール呼び出し引数を評価するAgenticBPBを扱う技術記事。

## 著者の主張

- 著者は、一般的な事前学習や教師モデルを使わず、32Kコンテキストでエージェント軌跡から学習した22.8M非埋め込みパラメータのモデルが、SWE-bench Verifiedのsubset91で3件を解決したと報告している。また、495件の留保Devセッションにおけるツール呼び出しJSON引数のbits per UTF-8 byteをモデル選定に使い、データ構成、評価条件、アーキテクチャ消融、学習レシピを説明している。

## 裏取り・注意点

- 記事に具体的なデータ・設定・評価条件と研究手順が記載されているため、記事自体を出典とする。数値や効果は著者の報告であり、独立した再現・実測や手順の実用性は未確認。関連する公開リポジトリのREADMEには、ベンチマークの評価指標、データ構築、実行例、8基のH100環境などの説明があるが、記事中の全実験結果を独立に検証したものではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 著者記事: https://wenhaochai.com/blogs/swe-pretrain.html
関連リポジトリREADME: https://github.com/wenhaochai/swe-pretrain

## 変更履歴

- 2026-12-28: 初回登録
