---
name: "pi-yt"
genre: "other"
url: "https://github.com/heohlee/pi-yt"
repo: "heohlee/pi-yt"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-11-09"
updated: "2026-12-21"
forks: 0
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 77
size_kb: 506
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinuxをサポート対象とし、macOSは未テスト、Windowsは非対応としている。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/GitTrend0x/status/2124035114074046702"]
fetched_at: "2026-12-26T10:16:26.190501+00:00"
---

# pi-yt

## 出来ること

- PiからYouTubeライブラリを再生する。README記載の機能は、Recommended、History、Watch later、Liked videos、プレイリスト、キュー、検索のオーバーレイ表示、再生・シャッフル・キュー操作・シーク・音量調整、Piステータスバーでの再生状況表示。

## 目的・背景

- YouTube自体へ直接接続するのではなく、yt-dlpで選択したブラウザープロファイルからライブラリを読み込み、mpvで音声を再生し、IPCソケット経由で再生を制御する構成。

## 依存関係

- Pi、Node.js 24以降、mpv、yt-dlpが必要。READMEではPiがyt-dlpを導入・更新できる場合がある一方、mpvは利用者が導入するよう案内すると説明している。

## 実行条件

- README記載ではLinux対応、macOS未テスト、Windows非対応。ブラウザーのYouTubeセッションを使う場合は、サインイン済みのプロファイルを選ぶ。アカウントなしでは検索のみ利用できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Piで `pi install npm:@heohlee/pi-yt` を実行して導入し、Pi上で `/yt` を実行して利用するブラウザーを選ぶ。GitHubから導入する場合は `pi install git:github.com/heohlee/pi-yt`。

## 変更履歴

- 2026-12-26: 初回登録
