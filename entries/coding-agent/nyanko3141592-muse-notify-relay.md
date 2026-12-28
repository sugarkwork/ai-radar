---
name: "muse-notify-relay"
genre: "coding-agent"
url: "https://github.com/nyanko3141592/muse-notify-relay"
repo: "nyanko3141592/muse-notify-relay"
license: "Apache-2.0"
stars: 3
language: "Python"
created: "2026-12-26"
updated: "2026-12-28"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 5
size_kb: 147
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、外出先からの実機接続とプッシュ通知の一連のテストは未完了。READMEに記載された設計・機能説明と、実機で確認された動作は区別して扱う。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/KOF97AI/status/2137454371718021511"]
fetched_at: "2026-12-28T15:35:47.538191+00:00"
---

# muse-notify-relay

## 出来ること

- READMEでは、T3 Code、Codex、Claudeなどの実行レーンからMuseへ、完了・入力待ち・失敗の状態を固定テンプレートの通知として返すmacOSリレーと説明されている。レーンにSDKトークンや自由形式の通知権限を渡さず、ローカルでタスク情報と進捗ファイル・成果物を確認してから通知する設計。初回のBLEペアリング後はBLE広告を停止し、通常時はmacOS LaunchAgentからMuse VMへアウトバウンドWSS接続する構成とされる。

## 目的・背景

- READMEでは、MuseからCodexやClaude等へタスクを送る経路に対し、実行レーンの終了・停止・失敗をMuseへ返す通知経路が組み込まれていない問題を補う目的としている。記載された機能や安全設計はリポジトリ作者の説明であり、独立した実機検証結果ではない。

## 依存関係

- README記載の前提は、macOS（CoreBluetooth、Keychain、launchd、xcode-selectで導入するswiftc）、Node.js 22以上、uv、T3 Codeの公開t3 CLI、MuseアカウントとMuse Gadget SDKトークン、初回BLEペアリング用のMuseアプリ搭載モバイル端末。Node.jsは外部npm依存なしと記載されている。

## 実行条件

- READMEの対象OSはmacOS（Apple SiliconまたはIntel）。README記載のiPadペアリングUIは実機未確認。外出先からの実機接続・プッシュ配信テストも未完了とされている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順は、リポジトリをcloneして `bash scripts/install.sh --setup` を実行し、対話セットアップでMuse Gadget SDKトークンを登録、MuseアプリからBLEペアリングする流れ。セットアップ後は `muse-relay status` と `muse-relay verify` で状態・事前チェックを確認できる。READMEには `muse-relay verify --live` による固定テンプレート通知のライブ確認も記載されている。

## 変更履歴

- 2026-12-28: 初回登録
