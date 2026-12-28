---
name: "AI Boot Animations"
genre: "other"
url: "https://github.com/wynneceles/ai-boot-animations"
repo: "wynneceles/ai-boot-animations"
license: "GPL-3.0"
stars: 367
language: "C#"
created: "2026-11-17"
updated: "2026-12-28"
forks: 33
open_issues: 7
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 477711
archived: false
flags: ["unverified"]
risk_notes: "キャラクターと衣装には別途権利説明があり、各フォルダーの assets/LICENSE.md を確認するようREADMEに記載されています。Linuxはベータ扱いで、README上ではAntigravity版のみ提供されています。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/bkdgiffug/status/2137549882894479395"]
fetched_at: "2026-12-28T15:44:33.617757+00:00"
---

# AI Boot Animations

## 出来ること

- Claude、ChatGPT/Codex、Antigravity、DeepSeek Harness向けに、アプリ起動時のアニメーションと半透明のループ背景を追加します。READMEではアニメーションの再生や背景の有効化、背景不透明度、音量などを設定できると説明されています。

## 目的・背景

- AIデスクトップアプリの起動時にアニメーションを表示し、その後にアプリ画面と動的背景を重ねるためのプロジェクトです。READMEによると、各アニメーションは独立した小プログラムとして動作し、対象アプリ本体を変更しない設計です。

## 依存関係

- READMEでは、macOSのソースビルドにXcode Command Line Toolsが必要とされています。WindowsのClaude版はWindows付属のコンパイラーでインストール時にビルドすると説明されています。

## 実行条件

- README記載の条件はmacOS 13以降（Apple Silicon、Intel）、Windows 10/11、LinuxのX11またはWayland（ベータ）です。Linuxで提供されるのはAntigravity版のみと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのInstallから利用するアプリとOSの手順を選びます。macOSとLinuxはシェル用インストールコマンド、WindowsはPowerShell用コマンドが掲載されています。ソースからビルドする場合はリポジトリをcloneし、対象フォルダーでinstall.shを実行する手順がmacOS向けに記載されています。

## 変更履歴

- 2026-12-28: 初回登録
