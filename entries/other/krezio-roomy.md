---
name: "Roomy"
genre: "other"
url: "https://github.com/krezio/roomy"
repo: "krezio/roomy"
stars: 2533
forks: 111
open_issues: 0
size_kb: 6064
language: "C#"
created: "2026-11-12"
updated: "2026-12-28"
archived: false
license: "MIT"
commits_30d: 30
commits_90d: 73
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-30"
first_seen: "2026-12-30"
sources: ["https://x.com/bkdgiffug/status/2137927370384556205"]
fetched_at: "2026-12-30T01:22:19.715239+00:00"
---

# Roomy

## 出来ること

- Windowsの一時ファイル、アプリやブラウザーのキャッシュ、古いインストーラーなどを調査できる。Space mapではドライブ内をフォルダーごとにたどり、大きなファイルを確認できる。READMEによると、スキャンは読み取り専用で、削除は利用者がClean upを押すまで実行されない。削除対象のファイルは既定では完全に削除されるため、確認画面で対象を確認する。

## 目的・背景

- Cドライブなどの使用容量を調べ、不要なデータの整理を支援する無料のオープンソースツール。READMEによると、アカウントやテレメトリーは不要だが、通常版は起動時にGitHubへ最新版の確認を行う。この確認は設定で無効化でき、Microsoft Store版では行われない。

## 依存関係

- ソースから実行する場合は.NET 10 SDKが必要。

## 実行条件

- Windows 10 version 2004以降またはWindows 11が必要。通常は管理者権限なしで動作するが、Windows Updateの残存ファイルなど一部の項目を対象にするには管理者権限が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEに記載されたMicrosoft StoreまたはGitHub Releasesから入手する。起動後にスキャンし、候補と削除方法を確認してから必要な項目を選び、Clean upを実行する。

## 変更履歴

- 2026-12-30: 初回登録
