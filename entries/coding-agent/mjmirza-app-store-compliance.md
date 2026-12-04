---
name: "App Store Compliance Playbook"
genre: "coding-agent"
url: "https://github.com/mjmirza/app-store-compliance"
repo: "mjmirza/app-store-compliance"
license: "unknown"
stars: 8433
language: "Shell"
created: "2026-06-06"
updated: "2026-11-28"
forks: 654
open_issues: 38
commits_30d: 69
commit_cadence: "daily"
commits_90d: 94
size_kb: 2189
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/studio_yebisu/status/2126640599910719608"]
fetched_at: "2026-11-28T18:32:20.159807+00:00"
---

# App Store Compliance Playbook

## 出来ること

- READMEによると、iOS・Androidアプリをスキャンし、検出事項をファイル名や行番号、修正案とともに表示します。`BLOCKED.`は重大なリスクを検出、`CLEAR.`はコード内に重大なリスクを検出しなかった状態を示します。承認を保証するものではなく、スキャンで確認できない事項は人による確認が必要です。

## 目的・背景

- アプリ審査での差し戻しにつながる問題を提出前に確認し、修正や再提出の手戻りを減らすことを目的とするチェックリストとガードです。READMEは、デモアカウントとプライバシー申告の整合性を優先確認事項として挙げています。

## 依存関係

- README記載の基本スキャン手順にはgitとbashが必要です。AIコーディングツール向けインストールは、Claude Code以外ではpython3も必要と記載されています。

## 実行条件

- READMEの基本手順は、リポジトリをcloneした後にbashで`agent-os/hooks/app-store-compliance-guard.sh`を対象アプリのパスに対して実行します。iOSまたはAndroidのプロジェクトが見つからない場合やスキャンファイルを書き込めない場合は`NOT CHECKED.`となることがあります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順は、`git clone https://github.com/mjmirza/app-store-compliance ~/repositories/app-store-compliance`の後、`bash ~/repositories/app-store-compliance/agent-os/hooks/app-store-compliance-guard.sh "/path/to/your/app"`を実行します。対象パスをアプリのフォルダーに置き換えます。

## 変更履歴

- 2026-12-04: 初回登録
