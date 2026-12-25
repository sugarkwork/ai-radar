---
name: "Pi Messenger"
genre: "coding-agent"
url: "https://github.com/nicobailon/pi-messenger"
repo: "nicobailon/pi-messenger"
license: "unknown"
stars: 762
language: "TypeScript"
created: "2026-01-23"
updated: "2026-12-03"
forks: 60
open_issues: 7
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 3
size_kb: 1415
archived: false
flags: ["unverified"]
risk_notes: "README抜粋が途中で終わっているため、抜粋にない依存関係や追加条件は不明。READMEの機能説明は作者の記述で、独立した動作検証ではない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/GitTrend0x/status/2136356293103251546"]
fetched_at: "2026-12-25T18:45:18.433654+00:00"
---

# Pi Messenger

## 出来ること

- READMEでは、共有フォルダを使って複数のPi coding agentが互いの状態を確認し、メッセージ送信、タスクの割り当て、ファイル予約を行う拡張として説明されている。Crew機能ではPRD等からタスクを組み立て、依存関係に応じて並行実行する手順も記載されている。これらはREADME上の作者による機能説明。

## 目的・背景

- 異なるターミナルで動く複数エージェントが、共有フォルダを介してチャットルームのように連携することを目的としている。READMEはデーモンやサーバーを使わずファイルを使うと説明している。

## 依存関係

- README抜粋から個別の依存パッケージやバージョンは確認できない。

## 実行条件

- READMEのバッジには対応プラットフォームとしてmacOSとLinuxが記載されている。Pi coding agent向け拡張として案内されている。README抜粋には必要なPiのバージョンやその他の実行条件は記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の導入コマンドは `pi install npm:pi-messenger`。参加後は `pi_messenger({ action: "join" })` で参加し、`reserve` でパスを予約、`send` で相手にメッセージを送り、`release` と `leave` で予約解放・退出する例がある。

## 変更履歴

- 2026-12-25: 初回登録
