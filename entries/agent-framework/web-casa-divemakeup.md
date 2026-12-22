---
name: "Dive Makeup"
genre: "agent-framework"
url: "https://github.com/web-casa/divemakeup"
license: "unknown"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿はApache 2.0と記載。現行READMEはMITNC-1.0とし、Apache-2.0を旧版に限定している。 投稿のApache 2.0という説明は現行READMEと相違する。READMEではMITNC-1.0とされ、Apache-2.0はv0.6.0〜v0.7.6の記述。投稿のv0.7.0とREADMEのv0.7.8は版が異なる。 GitHub APIでライセンスを確認できていません。"
repo: "web-casa/divemakeup"
stars: 1230
forks: 84
open_issues: 5
size_kb: 91963
language: "Go"
created: "2026-12-17"
updated: "2026-12-21"
archived: false
commits_30d: 70
commits_90d: 70
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/TiagerBao/status/2134522337269813725"]
fetched_at: "2026-12-21T08:57:20.561692+00:00"
---

# Dive Makeup

## 出来ること

- 作者によると、画面上の視覚的な案内と音声指導を行い、明示的な許可の下でPC操作を支援する。BYOKのモデル設定、ローカル推論、MCP連携を備える。既定は読み取り専用。

## 目的・背景

- デスクトップ操作の学習支援と制御可能なAI操作を、複数OSと選択可能なモデルで提供することを目的とする。

## 依存関係

- READMEはGo、MyGo Native GPUを使用すると説明。ローカル推論の選択肢は組み込みllama-server、Ollama、LM Studio、Lemonade、oMLX。

## 実行条件

- READMEの対象はmacOS 14以上、Windows 10/11、Linux Wayland/X11。各OSのarm64/amd64を掲載。既定は読み取り専用で、書き込みには明示的な許可が必要とされる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式GitHub Releasesから対象OSの配布物を選び、SHA256SUMS.txtを確認する。READMEは公式サイトまたはReleasesを配布元として指定している。

## 変更履歴

- 2026-12-22: 初回登録
