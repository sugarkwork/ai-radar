---
name: "DIYPets"
genre: "other"
url: "https://github.com/smresponsibilities/diypets"
repo: "smresponsibilities/diypets"
stars: 11
forks: 1
open_issues: 70
size_kb: 46624
language: "Rust"
created: "2026-11-22"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135389648201425192"]
fetched_at: "2026-12-23T04:47:30.991724+00:00"
---

# DIYPets

## 出来ること

- デスクトップ上を歩くアニメーションペットを表示し、内蔵の動物を選ぶほか、独自のスプライトを作成・編集できます。Claude CodeまたはCursorに接続して、作業中のペットの反応を設定できます。AIエージェントなしでも利用できるとREADMEに記載されています。

## 目的・背景

- デスクトップ上で動くペットを使い、任意でコーディングエージェントと連携させるアプリとしてREADMEで紹介されています。

## 依存関係

- Linuxでは共有ライブラリが必要で、Ubuntu 24.04 x86-64向けの例としてGTK 3、Ayatana AppIndicator、XDO、GL、EGL、XKB、XCB関連ライブラリが挙げられています。Linuxのネイティブ実行には合成対応のX11またはXWayland環境などの条件があります。

## 実行条件

- README記載の配布方法は、Windows x64ではWinGet、Apple Silicon Macおよびx86-64 Linuxではリリースインストーラーです。Scoop、Homebrew、Cargoによる導入方法もあります。Linuxのネイティブ実行はWayland単独に対応せず、X11またはXWaylandの条件を満たす必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Windows x64ではPowerShellまたはWindows Terminalで `winget install diypets` を実行し、インストール後に新しいターミナルで `diypets` を実行します。macOS Apple SiliconまたはLinux x86-64では、READMEの公式インストーラーを取得して内容を確認してから実行します。

## 変更履歴

- 2026-12-23: 初回登録
