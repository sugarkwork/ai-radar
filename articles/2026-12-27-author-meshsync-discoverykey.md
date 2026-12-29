---
name: "MeshSyncのDiscoveryKeyがホットリロード時に同期されない問題"
genre: "article"
url: "https://github.com/meshery/meshsync/issues/852"
published: "2026-12-27"
flags: []
type: "article"
added: "2026-12-29"
first_seen: "2026-12-29"
risk_notes: ""
sources: ["https://x.com/samtagon38824/status/2137403166589431933"]
fetched_at: "2026-12-29T06:36:55.935623+00:00"
---

# MeshSyncのDiscoveryKeyがホットリロード時に同期されない問題

## テーマ

- MeshSyncのカスタムリソースをホットリロードした際、DiscoveryKeyに古い設定が残る問題を扱うGitHub issue。

## 著者の主張

- 投稿者は、実行時にspec.tierConfigを削除しても古いDiscoveryKeyが再同期時に参照され、tieredモードが残ると報告している。対応案として、applyWatchListでDiscoveryKeyを新しいDiscovery設定に同期し、削除時にはクリアすることと、設定の更新・削除を対象にしたテストを提案している。

## 裏取り・注意点

- issue上では、投稿者が修正と回帰テストを含むPR #855を提出したと報告し、同PRによりissueは完了としてクローズされている。対象バージョンでの動作や修正の実用性・再現性は未検証（unverified）。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 一次資料: https://github.com/meshery/meshsync/issues/852

## 変更履歴

- 2026-12-29: 初回登録
