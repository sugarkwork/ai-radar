---
name: "GPT Mini"
genre: "coding-agent"
url: "https://github.com/CoimgRain/Codex-Mini"
repo: "CoimgRain/Codex-Mini"
license: "unknown"
stars: 249
language: "HTML"
created: "2026-06-03"
updated: "2026-12-22"
forks: 43
open_issues: 1
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 22
size_kb: 11510
archived: false
flags: ["unverified"]
risk_notes: "機能、暗号化されたLAN接続、Proの中継、プライバシー保護に関する説明はREADME上の作者の記述で、独立した動作・安全性検証は未確認。READMEはソースを非商用利用に限り、商用利用には作者の事前の書面許可が必要としている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/bkdgiffug/status/2122404342556733628"]
fetched_at: "2026-12-22T07:04:29.778156+00:00"
---

# GPT Mini

## 出来ること

- READMEの説明では、PC上のChatGPT内Codexとスマートフォンのブラウザーを接続し、文字・画像・動画・ファイルを送り、Codexの応答や実行結果を確認できる。同じWi-Fiでは暗号化されたLAN接続を優先し、Pro利用時はLAN外からサーバー中継経由で接続するとしている。これらはREADMEに記された機能説明で、独立検証は未確認。

## 目的・背景

- PCの前にいないときも、スマートフォンからCodexへタスクを送り、進行状況を確認するためのブリッジツール。READMEによると、Codexのログイン状態やスレッド操作はユーザー自身のPC上で扱い、外部サーバーはPro利用時の中継に使う。

## 依存関係

- READMEは、PCに最新のChatGPT（Codexを含む）がインストールされ、Codexを利用できる状態であることを前提としている。macOSでは初回に自動操作のアクセシビリティ／オートメーション権限が必要になる場合がある。

## 実行条件

- README記載の現行ビルドはmacOS（Apple SiliconまたはIntel）とWindows 10/11 64-bitに対応。Android APKはスマートフォン用WebView版で、デスクトップ側ではMacまたはWindowsのGPT Miniが必要。ソース版は利用者による導入・改造向けとされる。利用条件は非商用に限られ、商用利用には作者の事前の書面許可が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のOSに対応するDMGまたはWindows EXEを入手する（Androidから使う場合はAPKもインストールする）。2. macOSではDMG内のGPT Mini.appをApplicationsへドラッグし、WindowsではEXEを実行してインストールする。3. ChatGPTを起動しCodexが使えることを確認してGPT Miniを開く。4. コントロールパネルで新しいHTTPSのQRコードを再スキャンするか、URLをコピーしてスマートフォンで開く。5. 同じWi-FiではLAN接続を使い、LAN外から使う場合はProの外部接続を利用する。旧HTTP URLは使わないようREADMEが案内している。

## 変更履歴

- 2026-12-22: 初回登録
