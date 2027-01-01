---
name: "memory-curator"
genre: "coding-agent"
url: "https://github.com/Rick-newbit/memory-curator"
license: "unknown"
flags: ["unverified"]
risk_notes: "READMEはMIT + NO CLAUDE（MITNC-1.0）と記載していますが、提供された資料にLICENSE本文は含まれていないため、利用条件の詳細は未確認です。手順の実用性や再現性は独立検証していません。 GitHub APIでライセンスを確認できていません。"
repo: "Rick-newbit/memory-curator"
stars: 218
forks: 28
open_issues: 0
size_kb: 50
language: "unknown"
created: "2026-11-28"
updated: "2026-12-20"
archived: false
commits_30d: 3
commits_90d: 7
commit_cadence: "monthly"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/beautysheep1/status/2137942218727961005"]
fetched_at: "2027-01-01T00:14:25.053017+00:00"
---

# memory-curator

## 出来ること

- AIの長期記憶を「時間戳 + 一句话事实」の形式で記録し、次回使う場面に応じて分類・整理するskill。失効記憶は段階的に扱い、削除前にユーザーへ一覧を提示して確認を得る手順を定めています。READMEは、本リポジトリに実行コードはなく、ルールは自然言語の手順として記述されていると説明しています。

## 目的・背景

- 長期記憶の記録・分類・失効管理を一貫した手順にまとめ、古い記憶の削除をユーザー確認の後に行うことを目的としています。READMEによると、記憶の記帳や失効日数の管理はAIが手作業で行い、数百件規模では整理に時間がかかる可能性があります。

## 依存関係

- READMEは実行コードがなく、手順を記したファイル一式として説明しています。別途ソフトウェア依存があるかは資料に記載されていません。

## 実行条件

- READMEはプラットフォームを限定しないと説明し、MuseではMEMORY.mdとmemory/scenes/のみを対象にする適応範囲を記載しています。他のプラットフォームでは各環境のskillsディレクトリに置くか、skill非対応のAIに関連ファイルを渡す方法を案内しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、Muse向けにはSKILL.mdとreferences/失効判断逻辑.mdを同じmemory-curatorディレクトリへ配置します。日本語版を使う場合はSKILL.ja.mdとreferences/失効判断逻辑.ja.mdを選び、ファイル名から「.ja」を外します。既存の同名skillがある場合は先にバックアップし、置き換えるかユーザーに確認します。

## 変更履歴

- 2027-01-01: 初回登録
