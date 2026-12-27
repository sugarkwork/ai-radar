---
name: "Sync-in"
genre: "other"
url: "https://github.com/Sync-in/server"
repo: "Sync-in/server"
license: "AGPL-3.0"
stars: 2065
language: "TypeScript"
created: "2025-07-13"
updated: "2026-12-25"
forks: 164
open_issues: 16
commits_30d: 82
commit_cadence: "daily"
commits_90d: 100
size_kb: 10731
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/0xGky/status/2131595396631929073"]
fetched_at: "2026-12-27T12:47:14.713054+00:00"
---

# Sync-in

## 出来ること

- 公式READMEによると、Sync-inは自己ホスト型のファイル保存・同期・チーム協業プラットフォーム。ドラッグ＆ドロップやファイルプレビューを備えたWeb UI、50以上の言語に対応するインターフェース、OIDC・LDAP・MFAを含む認証、スペース・共有・ゲスト・細かな権限設定、期限・パスワード・アクセス制限付き公開リンクを提供すると説明されています。Collabora Online、OnlyOffice、Euro-Officeとの文書編集連携、draw.ioでの図編集、Photopeaでの画像編集、全文検索、WebDAVにも対応すると記載されています。公式デスクトップ／CLIクライアントはWindows・macOS・Linux向けで、複数サーバーとの同期に対応するとREADMEにあります。

## 目的・背景

- ファイルを専有データベースに閉じ込めず、利用者が管理するインフラやデータへの制御を保ちながら、ファイル共有と協業機能を加えることを目的として説明されています。ファイルをファイルシステム上で読み取り可能な状態に保つ設計だとREADMEに記載されています。

## 依存関係

- READMEはオンライン文書編集にCollabora Online、OnlyOffice、Euro-Office、図編集にdraw.io、画像編集にPhotopeaとの連携を挙げています。個別の連携設定や追加依存関係はREADME抜粋に記載されていません。

## 実行条件

- READMEにはDockerおよびnpmでのセットアップ案内へのリンクがあります。具体的な必要バージョン、推奨リソース、対応OSなどの実行条件はREADME抜粋に記載されていません。

対応言語: READMEが述べるWeb UIの利用可能言語は50以上。個別の言語一覧は抜粋に記載なし。（出典: https://github.com/Sync-in/server）
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEから公式のDockerセットアップ（https://sync-in.com/docs/setup-guide/docker）またはnpmセットアップ（https://sync-in.com/docs/setup-guide/npm）を参照できます。README抜粋には実際のインストールコマンドや設定値は含まれていません。

## 変更履歴

- 2026-12-27: 初回登録
