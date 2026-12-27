---
name: "Arke"
genre: "other"
url: "https://github.com/Koimsurai/Arke"
repo: "Koimsurai/Arke"
license: "AGPL-3.0"
language: "Rust"
created: "2026-11-08"
updated: "2026-12-27"
forks: 1135
open_issues: 850
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 35765
archived: false
flags: ["unverified"]
risk_notes: "README抜粋はパフォーマンス節の途中で終わっており、依存関係、Linux対応の詳細、実行条件の全容はこの入力だけでは確認できない。性能値や「フリーズしない」等はREADME上の作者側の主張で、独立実測ではない。"
stars: 28600
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Feljoy_ix/status/2131278940589404439"]
fetched_at: "2026-12-27T20:25:21.524662+00:00"
---

# Arke

## 出来ること

- Windows向けファイルエクスプローラー。READMEでは、タブとワークスペース、分割表示、ファイル名検索と各種フィルター、コピーや一括リネーム、プレビュー、画像表示、ネットワーク共有や各種アーカイブの利用などを案内している。

## 目的・背景

- READMEは、ファイル一覧表示・ソート・サムネイル・検索・ファイル操作をUIスレッド外で行い、オフラインのネットワーク共有や大量ファイルのフォルダーでも操作を応答させる設計だと説明している。性能に関する説明や比較値はREADMEに記載された作者側の主張。

## 依存関係

- 添付READMEの範囲では依存関係の具体的な一覧を確認できない。

## 実行条件

- READMEにはWindows 10 version 1809以降またはWindows Server 2019以降が必要とある。x64およびARM64のインストーラーとポータブル版を配布。Linuxはbetaと記載されているが、抜粋内に詳細条件はない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載のGitHub Releasesから、環境に合うx64またはARM64のインストーラー／ポータブル版を選ぶ。READMEは公式配布先をGitHub ReleasesとScoop bucketとし、各リリースにSHA-256チェックサムがあると案内している。

## 変更履歴

- 2026-12-27: 初回登録
