---
name: "muse-surgeon"
genre: "coding-agent"
url: "https://github.com/CroudGoat/muse-surgeon"
repo: "CroudGoat/muse-surgeon"
license: "MIT"
stars: 25
language: "Python"
created: "2026-12-08"
updated: "2026-12-08"
forks: 4
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 268
archived: false
flags: ["unverified"]
risk_notes: "ベンチマークの数値はREADMEに記載された作者側の報告で、独立した再現確認はしていない。README自身も正答率差は統計的有意水準に達していないとしている。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2135687641433530560"]
fetched_at: "2026-12-24T05:15:52.194764+00:00"
---

# muse-surgeon

## 出来ること

- claim（主張）単位でメモリを管理し、矛盾・未登録の主張・休眠候補などを診断する。新規claimの出典引用をファイル内で照合し、承認ゲート後に修復を適用する。変更前のSHA-256確認と適用後の読み戻し検証、派生ファイルの古い記述の追跡にも対応する。

## 目的・背景

- READMEでは、古くなった事実、矛盾、重複、派生層に残った記述を診断・修復する「定期手術」スキルとして説明されている。MEMORY.mdは人間が読めるMarkdownのまま保ち、管理情報をclaims.jsonlに分ける設計。

## 依存関係

- Python 3の標準ライブラリのみを使用し、外部依存はないとREADMEに記載。Muse形式のワークスペースが対象。

## 実行条件

- MEMORY.md、~/memory/YYYY-MM-DD.mdのMemory Stream、~/dreams/の派生層を持つMuseワークスペースを想定。初回実行時に~/workspace/muse-surgeon/を作成するとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の基本診断コマンドは `python3 scripts/check_due.py`（既定の診断間隔は14日）と `python3 scripts/scan.py`。派生層の検証には `python3 scripts/scan.py --verify-derived` を使う。修復適用には承認済みパッチと期待ハッシュを用いる。

## 変更履歴

- 2026-12-24: 初回登録
