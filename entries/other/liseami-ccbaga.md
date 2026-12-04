---
name: "CCBaga"
genre: "other"
url: "https://github.com/liseami/CCBaga"
repo: "liseami/CCBaga"
license: "MIT"
stars: 3841
language: "Rust"
created: "2026-10-11"
updated: "2026-11-15"
forks: 388
open_issues: 19
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 4209
archived: false
flags: ["unverified"]
risk_notes: "投稿には「独立したブラウザーフィンガープリント」とあるが、READMEは付属のFingerprint Chromiumプロファイルのフィンガープリントを扱うと説明している。READMEで投稿の「一键切换」「言語・タイムゾーン調整」「ブラウザー・システム・ネットワーク出口の比較」に関連する機能は確認できる一方、投稿の全表現どおりの詳細や個々のチェック項目は添付範囲では確認できない。投稿の「近期高星」は投稿者の表現で、独立した評価ではない。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/bkdgiffug/status/2120677203306496326"]
fetched_at: "2026-12-04T19:24:05.737644+00:00"
---

# CCBaga

## 出来ること

- Claude CodeとClaude DesktopのローカルID状態を保存・切り替え・空のワークスペースで開始する機能、付属ブラウザーのフィンガープリント更新と再起動、地域に応じた言語・タイムゾーン設定、ブラウザーと端末の読み取り値を実際のネットワーク出口と比較する環境チェックをREADMEが説明している。投稿者も複数アカウントの切り替え、言語・タイムゾーン調整、環境情報の照合を述べている。これらは資料上の機能説明であり、個別環境での動作を独立に実測したものではない。

## 目的・背景

- READMEは、海外在住または海外旅行中の利用者が自身のClaude IDを管理する用途を掲げ、Anthropicの公式利用規約に反する使用を禁じている。設定変更と、その効果を確認する操作は別と説明している。

## 依存関係

- READMEによると、CCBaga-Aがネイティブ操作を担い、CCBaga-Bが分離されたFingerprint Chromiumプロファイルを実行する。両アプリは連携し、ブラウザーの計測値をローカルセッション経由でホストへ返す。Linux x86_64ではGTK 3とWebKitGTK 4.1が必要。

## 実行条件

- READMEに記載された対象はmacOS 12以降（Apple Silicon）、Linux x86_64、Windows 10/11 x86_64。Intel MacとLinux ARM64は非対応。LinuxはGTK 3およびWebKitGTK 4.1が必要で、Windowsのインストーラーは未署名でSmartScreenが表示される場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順では、公式GitHub ReleasesからmacOS版DMGを取得し、CCBaga-AとCCBaga-Bの両アプリをApplicationsへ移して、CCBaga-Aを起動する。日常設定はEasy setupで地域を選び、実行する操作を選択する。地域選択はパブリックIPを変更しない。

## 変更履歴

- 2026-12-04: 初回登録
