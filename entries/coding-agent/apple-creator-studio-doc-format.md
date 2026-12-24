---
name: "Creator Studio Document Format"
genre: "coding-agent"
url: "https://github.com/apple/creator-studio-doc-format"
repo: "apple/creator-studio-doc-format"
stars: 315
forks: 8
open_issues: 1
size_kb: 1808
language: "Python"
created: "2026-11-16"
updated: "2026-11-20"
archived: false
license: "Apache-2.0"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・実行条件。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/giginet/status/2123239448741880244"]
fetched_at: "2026-12-24T12:49:59.367040+00:00"
---

# Creator Studio Document Format

## 出来ること

- Keynoteから書き出した.keyxファイルのスライド、テキスト、画像、表、グラフ、スタイルなどを読み取れる。プレゼンテーションの新規作成、編集、保存前の形式ルール検証にも対応するとREADMEに記載。コーディングエージェント向けスキルも提供される。

## 目的・背景

- Apple Creator StudioのKeynote Interchange Format（.keyx）をPythonから扱うライブラリ。READMEには、Keynoteを使わずに.keyxを読み書きでき、プレビューにはAppleデバイス上のKeynoteが必要とある。

## 依存関係

- README記載の前提はPython 3.13以降。コーディングエージェント向けスキルの利用には、このライブラリのインストールが必要。

## 実行条件

- pipでcreator-studio-doc-formatをインストールする手順が示されている。READMEの例ではPython APIでプレゼンテーションを作成し、.keyxとして保存する。プレビューにはAppleデバイス上のKeynoteを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例に従い、`creator_studio_doc_format.core`から必要な型を読み込み、`Presentation`と`KeyxDocument`を構成して`doc.save("hello.keyx")`で保存する。エージェントスキルはREADME記載の`gh skill install apple/creator-studio-doc-format creator-studio-doc-format`で導入する。

## 変更履歴

- 2026-12-24: 初回登録
