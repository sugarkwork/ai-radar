---
name: "Zpi"
genre: "coding-agent"
url: "https://github.com/syuchua/zpi"
repo: "syuchua/zpi"
license: "MIT"
stars: 53
language: "Zig"
created: "2026-11-22"
updated: "2026-12-26"
forks: 7
open_issues: 0
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 7067
archived: false
flags: []
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
risk_notes: ""
sources: ["https://x.com/rS_alonewolf/status/2137194294507110792"]
fetched_at: "2026-12-28T00:28:01.690027+00:00"
---

# Zpi

## 出来ること

- Zig製のターミナルコーディングエージェント。READMEでは、Context Modeが長いログ等のツール出力を扱い、必要に応じて元情報を検索・取得する仕組みを紹介している。README記載のローカル800行ログ試験では、検索・取得分を含む総リクエストバイト数がOFF時139.3 kBからAUTO時29.1 kBとなり、79.1%減少したと報告されている。これはREADME上の計測報告であり、独立した再測定ではない。

## 目的・背景

- READMEは、ネイティブ起動、メモリ使用量の小ささ、Zig製の対話型ターミナル、OSレベルのサンドボックスを重視する実験的なコーディングエージェントとして説明している。

## 依存関係

- ソースからビルドする場合はZig 0.17.0が必要。rgとfd/fdfindは任意で、grepとfindを利用する代替手段がREADMEに記載されている。

## 実行条件

- README記載のプリビルト版はmacOS arm64/x64、Linux x64/arm64（glibc・musl）、Windows x64 previewに対応。WindowsではOSサンドボックスによる隔離がない旨が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick Startでは、macOS/LinuxはHomebrewで `brew install syuchua/tap/zpi`、またはシェルインストーラーを使って導入し、初回起動時のウィザードまたは `zpi init` でプロバイダー等を設定して `zpi` を実行する手順を案内している。ソースからビルドする場合はZig 0.17.0を用意し、`zig build` を実行する。

## 変更履歴

- 2026-12-28: 初回登録
