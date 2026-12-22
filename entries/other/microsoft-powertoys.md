---
name: "Microsoft PowerToys"
genre: "other"
url: "https://github.com/microsoft/PowerToys"
repo: "microsoft/PowerToys"
license: "MIT"
stars: 142679
language: "C"
created: "2019-05-01"
updated: "2026-12-21"
forks: 8785
open_issues: 6315
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 603908
archived: false
flags: ["unverified"]
risk_notes: "投稿にある「4台のPCを同時操作」「デバイス間コピー＆ペースト」「全機能無料」の詳細条件は、確認したREADMEでは確認できない。READMEはMouse Without Borders、Advanced Paste、Text Extractor、Always on Top、PowerRename、File Explorer Add-onsの掲載を確認しているが、各機能の具体的な能力や条件までは示していない。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/awe0_io/status/2135024670005137905"]
fetched_at: "2026-12-22T02:15:56.993509+00:00"
---

# Microsoft PowerToys

## 出来ること

- 公式READMEによると、PowerToysはWindowsのカスタマイズと日常作業の効率化を助けるユーティリティ集で、30種類を超えるユーティリティを含む。READMEの一覧にはMouse Without Borders、Advanced Paste、Text Extractor、Always on Top、PowerRename、File Explorer Add-onsなどがある。各機能の詳しい使い方や投稿にある台数・動作条件は、確認したREADMEだけでは分からない。

## 目的・背景

- Windowsをカスタマイズし、日常作業を効率化するためのユーティリティ集としてMicrosoftが公開している。

## 依存関係

- 確認したREADMEには依存関係の記載なし。

## 実行条件

- Windows向け。詳細なシステム要件はREADMEから案内されるインストール文書を参照するよう記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの手順では、PowerToysのGitHub Releasesを開き、Assetsから端末のアーキテクチャとインストール範囲に合うファイルを選ぶ。通常の端末向けとしてx64 per-userが案内されている。WinGetを使う場合は、ユーザー範囲なら `winget install Microsoft.PowerToys -s winget`、全ユーザー向けなら `winget install --scope machine Microsoft.PowerToys -s winget` を実行する。

## 変更履歴

- 2026-12-22: 初回登録
