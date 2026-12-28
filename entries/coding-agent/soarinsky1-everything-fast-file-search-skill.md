---
name: "Everything Fast File Search Skill"
genre: "coding-agent"
url: "https://github.com/soarinsky1/everything-fast-file-search-skill"
flags: ["unverified"]
risk_notes: "非公式のコミュニティ連携。Everythingの通常インデックスにファイル内容が含まれないという投稿者の説明は、添付READMEでは確認できない。検索結果は候補の場所を示すもので、正当性や意味上の関連性を保証しない。README記載の機能・制約は独立実測していない。"
repo: "soarinsky1/everything-fast-file-search-skill"
stars: 23
forks: 0
open_issues: 2
size_kb: 70
language: "PowerShell"
created: "2026-08-09"
updated: "2026-10-25"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/CY160909/status/2130443751332180017"]
fetched_at: "2026-12-28T21:58:45.151992+00:00"
---

# Everything Fast File Search Skill

## 出来ること

- Everythingのインデックスを`es.exe`経由で検索し、ルート指定、件数上限、拡張子やファイル・フォルダーの絞り込みに対応するとREADMEに記載。CSV・JSON出力や、少数候補への任意のSHA-256計算も案内されている。検索結果はファイル候補の特定用で、内容の正しさや権威性を示すものではない。

## 目的・背景

- 大きなディレクトリを再帰的に走査する代わりに、既存のEverythingインデックスで候補パスを絞り、エージェントに渡す情報量を抑えることを目的としている。

## 依存関係

- Windows、Everything 1.4以降のデスクトップクライアント、Everything CLIの`es.exe`、Windows PowerShell 5.1以降が必要。EverythingのインストールはSkillに含まれない。

## 実行条件

- Everythingクライアントがインストール済みでバックグラウンド実行中であること。通常の検索では準備状態を確認し、クライアント起動は`-AllowStart`を明示して許可した場合のみ行う設計とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリ内の`everything-fast-file-search`フォルダーをユーザーSkillディレクトリへコピーしてCodexを再起動する。例として、`Search-Everything.ps1`に`-Query`、`-Root`、`-MaxResults`を指定する検索手順がREADMEに掲載されている。

## 変更履歴

- 2026-12-28: 初回登録
