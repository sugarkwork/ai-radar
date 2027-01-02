---
name: "MemGist"
genre: "rag"
url: "https://github.com/KainingLiu/MemGist"
repo: "KainingLiu/MemGist"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEではコードとチェックポイントは「Coming Soon」とされており、現時点でリポジトリから実行可能な実装を入手できるかは確認できない。README掲載の性能値は著者らの報告であり、独立検証ではない。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
stars: 9
forks: 0
open_issues: 1
size_kb: 12508
language: "HTML"
created: "2026-12-24"
updated: "2026-12-30"
archived: false
commits_30d: 26
commits_90d: 26
commit_cadence: "daily"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/crazyMLguy/status/2139200409659171000"]
fetched_at: "2027-01-02T13:07:31.819167+00:00"
---

# MemGist

## 出来ること

- READMEによると、MemGistは選択した層の潜在メモリとGPU外に保存した原文を組み合わせ、モデルが保存・想起・逐語検索を制御する長期メモリアーキテクチャ。著者らは5つの長期会話メモリベンチマークで評価し、A800での推論効率も測定したと報告している。

## 目的・背景

- 長い履歴をすべてKVキャッシュに保持する方式のGPUメモリ量や推論コストを抑えつつ、潜在表現による要約的な想起と必要時の原文取得を両立することを目的としている。

## 依存関係

- READMEはQwen3.5-4Bの層7、15、23を使う設計を説明している。実行用コードや依存パッケージの一覧は、提供されたREADME本文では確認できない。

## 実行条件

- README記載の推論効率測定はNVIDIA A800 80 GB GPU 1基で、ウォームアップ後5回の中央値、生成128トークンまでのエンドツーエンド計測。コードとチェックポイントはREADME上で「Coming Soon」とされており、利用可能な実行条件は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 実行手順はREADMEに記載されていない。READMEのProject PageおよびarXiv論文へのリンクから研究内容を参照できる。

## 変更履歴

- 2027-01-02: 初回登録
