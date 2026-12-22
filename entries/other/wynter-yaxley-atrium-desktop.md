---
name: "Atrium Desktop"
genre: "other"
url: "https://github.com/wynter-yaxley/atrium-desktop"
repo: "wynter-yaxley/atrium-desktop"
license: "MIT"
stars: 1688
language: "C++"
created: "2026-10-31"
updated: "2026-12-22"
forks: 131
open_issues: 26
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 47825
archived: false
flags: ["unverified"]
risk_notes: "投稿者が述べる右側の台前調度、世界時計・農历カレンダー・CPU/メモリ監視ウィジェット、および「外観 - 材質」の局部拡大鏡と検索インデックスを無効にする手順は、確認できたREADME本文では確認できない。実用性・再現性は未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Zstar1158671/status/2135203348202786946"]
fetched_at: "2026-12-22T03:43:22.411350+00:00"
---

# Atrium Desktop

## 出来ること

- 公式READMEでは、Windowsデスクトップ上にタスクバー、メニューバー、スタートメニュー、ランチャー、検索、通知、コントロールセンター、ウィジェットなどを提供すると説明している。液体・すりガラスの材質や透明度、ぼかし、屈折などを設定でき、タスクバーやランチャーなど一部の画面は個別の材質設定にも対応すると記載。

## 目的・背景

- Windowsの使い方を保ちながら、デスクトップ上の複数の画面要素を一貫したデザインにまとめることを目的としているとREADMEに記載。システムファイルを変更せず、終了するとWindows標準のタスクバーが戻るとも説明している。

## 依存関係

- READMEでは一般的な必須依存関係の一覧は確認できない。WSLファイル検索には、対象のWSLディストリビューションでGNU findとrealpathが必要と記載。拡張検索は任意機能で、管理者承認後にAtriumIndexerサービスを導入すると説明している。

## 実行条件

- READMEはWindows 11向けとして案内している。通常利用ではサービスのインストールや管理者権限は不要と記載。拡張検索を有効にする場合は一度管理者承認が必要。

対応言語: 設定センターのUI言語として簡体字中国語、英語、ロシア語、トルコ語、またはWindowsに追従する設定が記載されている。README本文では日本語UIは列挙されていない。（出典: https://github.com/wynter-yaxley/atrium-desktop）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「開始使用」案内はGitHubの最新リリースからダウンロードする方法を示している。材質は設定センターの「材质」ページで選択・調整できると記載。READMEで確認できた検索設定の例として、設定センターの「聚焦搜索」で「增强搜索」を有効にすると、管理者承認を経てIndexerサービスを導入し、ローカルディスク全体のファイル検索を利用できる。

## 変更履歴

- 2026-12-22: 初回登録
