---
name: "Skypro"
genre: "other"
url: "https://github.com/tu95/Skypro"
flags: ["malicious", "unverified"]
risk_notes: "READMEはソフトウェアによるComputer Use入力の検出回避と、sharingType=noneのウィンドウ取得を明示する。保護機構の回避や無断操作に悪用されるおそれがある。 保護ウィンドウの取得やソフトウェアによる入力検出への耐性は作者の説明に基づく。実機での再現性やWeChatでの動作は未確認。"
repo: "tu95/Skypro"
stars: 724
forks: 184
open_issues: 6
size_kb: 52193
language: "Swift"
created: "2026-12-16"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 49
commits_90d: 49
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/voidJan/status/2136121387362447438"]
fetched_at: "2026-12-25T05:02:58.939033+00:00"
---

# Skypro

## 出来ること

- 作者によると、DriverKit仮想HIDによる入力生成とSkyLightによる保護ウィンドウのミラー表示を独立して切り替えられる。状態確認用のテストパネルを内蔵する。

## 目的・背景

- macOSのComputer Use向け入力・画面取得を扱うユーティリティ。作者は対象プロセスへの注入やSIP無効化を不要としている。

## 依存関係

- Karabiner-DriverKit-VirtualHIDDevice v9.0.0をアプリに同梱。SwiftUIとObjective-C/Cを使用する。

## 実行条件

- Apple Silicon、macOS 13以降、画面収録・アクセシビリティ権限、仮想HIDドライバ拡張の有効化が必要とREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEではReleasesからアプリを取得してApplicationsに配置し、必要な権限とドライバ拡張を有効化した後、内蔵テストで状態を確認する手順を案内している。

## 変更履歴

- 2026-12-25: 初回登録
