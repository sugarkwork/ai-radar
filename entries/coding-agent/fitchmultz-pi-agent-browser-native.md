---
name: "pi-agent-browser-native"
genre: "coding-agent"
url: "https://github.com/fitchmultz/pi-agent-browser-native"
repo: "fitchmultz/pi-agent-browser-native"
license: "MIT"
stars: 266
language: "TypeScript"
created: "2026-04-09"
updated: "2026-12-17"
forks: 43
open_issues: 2
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 15707
archived: false
flags: ["unverified"]
risk_notes: "Windows対応はbest-effort。サインインプロバイダーによっては自動ブラウザーを拒否する場合があり、Web検索は料金が発生する可能性がある。"
type: "repo"
added: "2026-12-17"
first_seen: "2026-12-17"
sources: ["https://x.com/GitTrend0x/status/2121860813757555177"]
fetched_at: "2026-12-17T23:27:33.655590+00:00"
---

# pi-agent-browser-native

## 出来ること

- Pi から agent-browser を介して実ブラウザーを操作し、ページ確認、フォームのテスト、スクリーンショット取得を行う。ブラウザープロファイルをPi専用に保持でき、ログイン状態を再利用できる。

## 目的・背景

- Piからブラウザー作業を行う際に、普段使いのブラウザープロファイルを渡さず、専用プロファイルを使用する。

## 依存関係

- Pi 1.9.0以降、Node.js 24.x系の24.22.3以降または26.13.1以降、agent-browser 0.45.0以降が必要。agent-browser CLIは別途インストールする。任意のWeb検索機能にはEXA_API_KEYまたはBRAVE_API_KEYが必要で、検索料金が発生する場合がある。

## 実行条件

- READMEではApple Silicon搭載macOSとLinuxでテスト済み、Windowsはbest-effort対応。Brave、Chrome、Chromium、またはagent-browserがインストールしたChromiumを使用する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ```bash
npm install -g agent-browser
agent-browser install
pi install npm:pi-agent-browser-native
pi
```
Pi起動後、例として「Open https://example.com, follow the “Learn more” link and take a screenshot of the destination.」と依頼する。ログイン状態を作る場合はPiで `/browser-auth https://accounts.google.com` を実行し、自分でログインする。

## 変更履歴

- 2026-12-17: 初回登録
