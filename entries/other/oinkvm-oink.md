---
name: "Oink"
genre: "other"
url: "https://github.com/oinkvm/oink"
repo: "oinkvm/oink"
license: "GPL-3.0"
stars: 4722
forks: 420
open_issues: 139
size_kb: 13286
language: "Rust"
created: "2026-10-19"
updated: "2026-12-22"
archived: false
commits_30d: 0
commits_90d: 78
commit_cadence: "monthly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/Manorgw/status/2135253751900574013"]
fetched_at: "2026-12-22T22:04:52.873083+00:00"
---

# Oink

## 出来ること

- 公式READMEによると、複数のWindows・Mac間でキーボード、マウス、トラックパッドを共有して他の端末を操作できます。クリップボードは自動同期され、テキスト・画像・ファイルを端末間でドラッグ＆ドロップできます。ローカルネットワーク上で端末を自動検出し、通信は既定で暗号化されると説明されています。

## 目的・背景

- READMEは、複数のコンピューターをピアツーピアの共有ネットワークでつなぎ、各端末の入力機器を使って他端末を操作するソフトウェアと説明しています。

## 依存関係

- Windows 10 LTSC（LTSC 2019・LTSC 2021など）ではWebView2 Runtimeが含まれないため、Microsoft Edge WebView2 Runtime（Evergreen）の事前インストールが必要です。

## 実行条件

- MacはApple silicon（arm64）またはIntel（x64）、macOS 14.2以降。Intel Macは未テストと記載されています。Windowsはx64、Windows 10 version 1809（build 17763）以降またはWindows 11。Windows 10は22H2より前のバージョンが未テストです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEの案内に従い、GitHub Releases（https://github.com/oinkvm/oink/releases）からインストーラーを入手します。対応OSとバージョンを確認し、該当するWindows LTSC環境では先にWebView2 Runtimeをインストールしてください。

## 変更履歴

- 2026-12-22: 初回登録
