---
name: "公開情報からSGFを作って、通常の検索と比べた"
genre: "eval"
url: "https://github.com/LORE-AILabs/sgf-approximate-reproduction"
repo: "LORE-AILabs/sgf-approximate-reproduction"
license: "unknown"
stars: 0
language: "unknown"
created: "2026-12-19"
updated: "2026-12-19"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 23
archived: false
flags: ["unverified"]
risk_notes: "自作実装は非公開。結果は投稿者による合成文書での測定報告。論文著者のSGFの性能を示すものではなく、実用・再現性は独立に未確認。ライセンスは不明。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/LOREbeginning/status/2134499031028318702"]
fetched_at: "2026-12-21T10:02:28.078865+00:00"
---

# 公開情報からSGFを作って、通常の検索と比べた

## 出来ること

- SGFの公開情報をもとにした近似実装について、圧縮状態からの照会、原文再読、完全一致索引、BM25の比較結果を確認できる。投稿者の測定では正式名ありの128問でSGF＋原文照合94問、完全一致索引128問が正答。正式名を伏せた132問ではSGF 84問、BM25 83問だった。SGFは答えのない44問中12問で誤断定した。

## 目的・背景

- モデルを変更せず、古い履歴を固定サイズのfieldへ圧縮し、必要な原文を再読する仕組みを検討した記録。逐次読み込み時のfield・先頭・直近の論理サイズは4K〜32Kで最大19.69 MiB。原文、索引、モデル、作業用メモリは別に必要。論文の詳細非公開部分を投稿者が補った近似実装であり、原論文と同一条件の再現ではない。

## 依存関係

- 報告では google/gemma-4-E2B-it、CPU/GPU推論、比較用の完全一致索引とBM25を使用。実装コードと依存パッケージ一覧は公開されていない。

## 実行条件

- 投稿者の環境はRyzen 5 5600X、RX 9070 XT。初期CPU実験はFP32、12スレッド、greedy生成、回答上限48トークン。逐次版は256トークンずつ読み込み、先頭16、直近256、最大384 wellを保持した。OSと再実行手順は取得済みREADME範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの実験設計を参照し、合成台帳に正解・類似名・旧版・答えのない質問を用意する。場のみ、原文再読、完全一致索引、BM25を比較し、正答率、誤断定、準備と回答の時間、論理メモリを別々に集計する。公開実装がないため、このリポジトリからの実行コマンドは示されていない。

## 変更履歴

- 2026-12-22: 初回登録
