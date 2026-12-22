---
name: "pi-clipboard"
genre: "coding-agent"
url: "https://github.com/ZioTino/pi-clipboard"
repo: "ZioTino/pi-clipboard"
license: "MIT"
stars: 1
language: "TypeScript"
created: "2026-12-04"
updated: "2026-12-18"
forks: 0
open_issues: 0
commits_30d: 41
commit_cadence: "daily"
commits_90d: 41
size_kb: 989
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・性能・テスト件数は作者の説明であり、独立した実機検証は未確認。実用性と再現性も未確認。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/GitTrend0x/status/2134182018527232490"]
fetched_at: "2026-12-22T12:27:12.666358+00:00"
---

# pi-clipboard

## 出来ること

- Pi coding agentでクリップボードの画像を貼り付け、メッセージに画像添付として含める拡張機能。READMEでは、WSL、Linux、macOS、Windowsに対応し、貼り付け画像のプレビュー、複数画像、画像の削除、Windowsクリップボード履歴の利用などを説明している。これらはREADMEに記載された機能説明で、独立検証済みの結果ではない。

## 目的・背景

- Piのターミナル操作からクリップボード画像を扱えるようにし、貼り付けた画像を送信前に確認・削除できるようにする。READMEによると、Windows Terminalがctrl+vを先に処理してPiにキー入力が届かない場合がある。

## 依存関係

- README記載では、LinuxはX11でxclipまたはxsel、Waylandでwl-clipboardが必要。画像にはxclipまたはwl-pasteが必要で、xselはテキストのみ。macOSは追加要件なし。WSLは初回にWindows hostをコンパイルし、コンパイラがない場合はPowerShellへフォールバックすると説明されている。

## 実行条件

- Pi coding agentへの拡張機能として導入する。READMEにはnpmパッケージ、Gitのリリースタグ、ローカルチェックアウトからの導入方法がある。設定ファイルは ~/.pi/agent/pi-clipboard.json と記載。OS別要件や導入手順の実用性・再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- npmから導入する場合は `pi install npm:pi-clipboard` を実行する。貼り付けは設定されたキーを使い、キーが端末に処理される場合は `/paste` を使う。Windows Terminalでctrl+vをPiに届けるには、READMEの説明に従い `settings.json` でユーザーのPaste割り当てをctrl+shift+vへ移し、組み込みctrl+v割り当てを解除する。Windows Terminal 1.23未満では解除設定に `{ "id": "unbound", "keys": "ctrl+v" }` を使う。環境での動作は未確認。

## 変更履歴

- 2026-12-22: 初回登録
