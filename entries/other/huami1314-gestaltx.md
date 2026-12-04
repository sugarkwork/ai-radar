---
name: "GestaltX"
genre: "other"
url: "https://github.com/huami1314/GestaltX"
repo: "huami1314/GestaltX"
license: "GPL-3.0"
stars: 9062
language: "Swift"
created: "2026-11-09"
updated: "2026-11-17"
forks: 2782
open_issues: 112
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 1999
archived: false
flags: ["unverified"]
risk_notes: "READMEはiOS/iPadOS 27.x対応、26.x非対応としています。機能の利用可否や効果は端末・OS・Appleサービスに依存し、実機での動作はこの資料では確認していません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/awe0_io/status/2120063773411274942"]
fetched_at: "2026-11-27T22:14:32.323316+00:00"
---

# GestaltX

## 出来ること

- 作者のREADMEによると、iPhone/iPad向けにMobileGestaltの機能フラグやCacheExtraを読み取り・検索・追加・編集・削除できます。プリセットの適用前後を確認して検証付きで書き込み、個別の復元やバックアップ管理も行えます。plistのローカル編集、インポート／エクスポートにも対応します。プリセットは機能フラグを変更するもので、実際の効果は端末とOSに依存すると説明されています。

## 目的・背景

- 作者はセキュリティ研究・教育目的のアプリと説明し、所有または管理権限のある端末だけで使うよう案内しています。中国本土の端末ではApple Intelligenceや地域設定を使った有効化を試せるものの、モデル、OS、Appleサービスにも依存し、動作保証ではないとしています。

## 依存関係

- READMEではworse_queryを基盤として挙げ、SystemGroupへのアクセスにはiOS 27が必要と説明しています。署名には利用可能なApp Groupを含む証明書とプロビジョニングプロファイルが必要で、アプリとShare Extensionには共通のApp Groupを設定します。

## 実行条件

- README記載の対応環境はiOS/iPadOS 27.xで、26.xは端末上のMobileGestaltアクセスに非対応です。利用可能な機能は端末とOSにより異なります。ローカルplist編集にも対応します。

対応言語: UI言語: English（既定・フォールバック）、簡体字中国語、繁体字中国語（台湾・香港）、ベトナム語、ロシア語、ペルシア語、韓国語、スペイン語、日本語、トルコ語。（出典: https://github.com/huami1314/GestaltX）
日本語対応: UIは日本語（ja）に対応。READMEはiOSの言語設定に従うと説明。アプリ内の編集対象データや外部機能の日本語対応範囲は記載なし。（出典: https://github.com/huami1314/GestaltX）

## 最短手順

- READMEの案内では、GitHub ReleasesからIPAを取得し、署名・インストールして利用します。plistを取り込む場合は、ファイルアプリ等で対象plistの共有先にGestaltXを選び、アプリで確認して開きます。端末へ復元するときは一致するシステムキャッシュ形式が必要で、現在のファイルのバックアップと書き込み検証を行い、完了後に端末を再起動します。

## 変更履歴

- 2026-12-04: 初回登録
