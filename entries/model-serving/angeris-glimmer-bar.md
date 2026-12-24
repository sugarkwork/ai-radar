---
name: "glimmer-bar"
genre: "model-serving"
url: "https://github.com/angeris/glimmer-bar"
repo: "angeris/glimmer-bar"
license: "MIT"
stars: 18
language: "Python"
created: "2026-12-22"
updated: "2026-12-24"
forks: 3
open_issues: 0
commits_30d: 19
commit_cadence: "weekly"
commits_90d: 19
size_kb: 1222
archived: false
flags: ["unverified"]
risk_notes: "M2 MacBook Air（24 GB）以外での調整結果や再現性は未確認。READMEの性能値は作者側の報告で、独立した実測ではない。対象ビルドはmacOS 27以降が必要で、初回起動時にmacOSがブロックする場合がある。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/KOF97AI/status/2136113080040128890"]
fetched_at: "2026-12-24T18:49:19.825095+00:00"
---

# glimmer-bar

## 出来ること

- メニューバーからMuse Glimmer 1.5をローカル実行するアプリ。READMEではMLX、カスタムMetalカーネル、KVキャッシュによるウォームスタートを使用すると説明している。

## 目的・背景

- 作者はM2 MacBook Air（メモリ24 GB）向けにGPT-6.3-Astraを使って開発したと説明し、別のノートPCでは調整が必要としている。

## 依存関係

- モデルとアシスタントのダウンロードに16.1 GB必要。READMEに記載された構成はMLXとカスタムMetalカーネルを含む。

## 実行条件

- README記載のビルドはmacOS 27以降が必要。未公証のためmacOSに起動を止められる場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- DMGまたはZIPを取得し、glimmer-barをApplicationsへ移して起動する。モデルのダウンロード確認に応答する。手元のチップとメモリに合わせて調整する場合は、リポジトリのdocs/notes.mdをコーディングエージェントに読ませ、インストール、ベンチマーク、調整を依頼する。

## 変更履歴

- 2026-12-24: 初回登録
