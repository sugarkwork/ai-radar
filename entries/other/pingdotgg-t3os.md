---
name: "t3os"
genre: "other"
url: "https://github.com/pingdotgg/t3os"
repo: "pingdotgg/t3os"
license: "MIT"
stars: 849
language: "Python"
created: "2026-12-21"
updated: "2026-12-26"
forks: 51
open_issues: 33
commits_30d: 62
commit_cadence: "daily"
commits_90d: 62
size_kb: 691
archived: false
flags: ["unverified"]
risk_notes: "READMEはAlpha Release 0.0.6、2026-12-25時点の状態として説明している。作者による「日常作業のマシン起因エラーを約70%減らした」という記述は独立実測ではない。導入時は対象PCとUSBドライブを消去し、ディスク暗号化・バックアップ・ロールバックはない。READMEの提供範囲外の詳細は確認していない。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/studio_yebisu/status/2136583812452860001"]
fetched_at: "2026-12-26T05:28:40.786797+00:00"
---

# t3os

## 出来ること

- エージェント向けに設定したUbuntu 26.04 Serverのインストール用USBを作成し、予備PCへ導入する。導入後はSSH鍵で接続し、Claude Code、Codex、T3 Codeなどを利用する構成をREADMEが案内している。

## 目的・背景

- 作者は、エージェントの権限エラーや並行作業時の問題などを減らし、使っていないPCをエージェント用に活用する目的で作ったと説明している。作者は自身の複数台で日常利用し、Macとの比較でマシン起因エラーが約70%減ったと報告しているが、独立した検証結果ではない。

## 依存関係

- 導入作業にはT3 Code、Claude CodeまたはCodexなどのコーディングエージェントを使う手順が記載されている。予備PC、USBドライブ、作業用MacまたはLinux PC、ClaudeまたはChatGPTのアカウントかAPIキーが必要。Tailscaleは任意。個々のソフトウェア依存関係の網羅的な一覧はREADME抜粋で確認できない。

## 実行条件

- 予備PCは64-bit IntelまたはAMD、RAM 8 GB、ディスク128 GB以上が要件として記載されている。USBは8 GB以上。USB作成用PCはMacまたはLinuxで空き容量約10 GB。WindowsはWSL2経由で動く可能性があるが、実機では未確認。ARMは非対応。導入対象の内部ディスクとUSBドライブは消去される。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内では、作業用PCでコーディングエージェントを開き、README記載のcurlコマンドでアーカイブを取得・展開してから `~/t3os/setup/PLAYBOOK.md` に従う。PLAYBOOKを先に読み、消去対象ドライブとコピー内容を確認する。エージェントが提示する計画を確認してから進める。

## 変更履歴

- 2026-12-26: 初回登録
