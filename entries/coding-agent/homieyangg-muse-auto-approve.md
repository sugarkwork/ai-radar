---
name: "Auto Approve for Muse"
genre: "coding-agent"
url: "https://github.com/homieyangg/muse-auto-approve"
repo: "homieyangg/muse-auto-approve"
license: "MIT"
stars: 202
language: "JavaScript"
created: "2026-09-29"
updated: "2026-12-27"
forks: 31
open_issues: 3
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 42
size_kb: 5021
archived: false
flags: ["unverified"]
risk_notes: "非公式ツールで、READMEは自動承認によりアシスタントのアクセス内容に対する人の確認を省くと説明している。信頼ルールの範囲を確認して利用すること。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/Chenfacai0/status/2137012843136393553"]
fetched_at: "2026-12-27T20:04:51.124612+00:00"
---

# Auto Approve for Muse

## 出来ること

- muse.aiの承認カードでAllowをクリックし、設定した信頼ルールに合うサイト・操作・チャットのリクエストを自動承認するChrome拡張。カードに「Always allow」がある場合はそれを選択する。購入・チェックアウトのカードは設定にかかわらず自動承認されず、「Just this once」のみ表示される。GitHubリポジトリのREADMEに記載された機能で、独立した動作検証は未確認。

## 目的・背景

- 承認待ちでタスク、とくにスケジュール実行タスクが止まるのを避ける目的。READMEは非公式ツールでMetaまたはmuse.aiとは無関係と明記し、自動承認はアシスタントがアクセスできる内容への人の確認を省くと説明している。

## 依存関係

- Chrome拡張として動作する。README記載の配布方法はChrome Web Store、またはリポジトリからの手動導入。インストールスクリプトを使う場合はmacOS/Linuxでcurlとbash、WindowsでPowerShellを使用する。

## 実行条件

- Chromeで導入し、開いているmuse.aiタブを再読み込みして拡張を有効にする。手動導入ではChromeの拡張機能ページでDeveloper modeを有効化し、manifest.jsonを含むフォルダをLoad unpackedで選ぶ。READMEによるとUIは英語・繁体字中国語・簡体字中国語・日本語に対応し、承認カードは英語・繁体字中国語・日本語のmuse.aiアカウントに対応。

対応言語: UI: 英語、繁体字中国語、簡体字中国語、日本語。承認カード: 英語、繁体字中国語、日本語のmuse.aiアカウント。（出典: https://github.com/homieyangg/muse-auto-approve）
日本語対応: UIは日本語対応。日本語のmuse.aiアカウントの承認カードも対応対象としてREADMEに記載。（出典: https://github.com/homieyangg/muse-auto-approve）

## 最短手順

- READMEの手動導入手順: リポジトリをcloneまたはZIPで取得して展開し、Chromeでchrome://extensionsを開いてDeveloper modeを有効化。Load unpackedからmanifest.jsonを含むフォルダを選択し、muse.aiのタブを再読み込みしてツールバーアイコンから有効状態を確認する。ポップアップまたはSettingsで信頼対象を設定する。

## 変更履歴

- 2026-12-27: 初回登録
