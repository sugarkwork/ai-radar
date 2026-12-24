---
name: "Mac解锁助手（MacOverseas）"
genre: "other"
url: "https://github.com/yushu-ing/MacOverseas"
repo: "yushu-ing/MacOverseas"
license: "GPL-3.0"
stars: 1496
language: "Swift"
created: "2026-12-16"
updated: "2026-12-24"
forks: 114
open_issues: 5
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 18170
archived: false
flags: ["unverified"]
risk_notes: "READMEの説明では「Siri 使用任何模型」橋渡しはApple SiliconとmacOS 27.3（26C62）の国区千问拡張が対象で、macOS 27.3.1（26C91）以降はブロックされる。機能の記述は作者によるもので、独立した実機検証は未実施。READMEには依存関係の一覧は確認できない。"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/fhwofjow51260/status/2135718954807206345"]
fetched_at: "2026-12-24T04:47:36.580245+00:00"
---

# Mac解锁助手（MacOverseas）

## 出来ること

- 公式READMEは、Apple Intelligence、ChatGPT拡張、Siriの任意モデル連携、Apple News、国際版マップ、iCloud+ Private Relayなどの地域関連機能を診断・切り替えるmacOSアプリと説明している。Apple Silicon限定の機能があり、IntelではApple Newsや国際版マップなど一部機能のみ対応と記載。作者の説明によれば、Siriの任意モデル連携はmacOS 27.3の国区千问拡張をClaude、DeepSeek、GPT、Geminiなどにつなぐ機能だが、27.3.1以降はシステムポリシーにより利用できない。

## 目的・背景

- Appleの地域・ハードウェア条件によって利用できない機能を、macOS上で診断し、地域設定や関連コンポーネントを切り替えるためのネイティブアプリとして案内されている。READMEは、Apple Newsや国際版マップなど一部機能はSIPを無効化せずに利用できる一方、国行MacでApple Intelligenceを有効化する手順には限定的なSIP設定変更が関わると説明している。

## 依存関係

- READMEに依存ライブラリや外部パッケージの一覧は確認できない。

## 実行条件

- README記載の基本要件はmacOS 13以降、Apple SiliconまたはIntel。Apple Intelligence、ChatGPT拡張、Siriの任意モデル連携はApple Silicon限定。Apple IntelligenceはmacOS 15.1以降、中文・日本語UIでは15.4以降、ChatGPT拡張は15.2以降と記載されている。Siriの任意モデル連携はmacOS 27.3（26C62）の国区千问拡張が対象で、27.3.1（26C91）以降は動作がシステム側で阻止されるとREADMEに記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: READMEは日本語をアプリのUI言語として明記している。各機能の入力・出力言語対応を示す記載とは区別する。（出典: https://github.com/yushu-ing/MacOverseas）

## 最短手順

- READMEの案内では、ReleasesからUniversal 2 DMGまたはZIPを取得し、DMGを開いて「Mac解锁助手.app」をアプリケーションフォルダへ移動する。初回起動時にmacOSがブロックする場合の解除方法として、READMEはシステム設定の「プライバシーとセキュリティ」から「それでも開く」を選ぶ方法、または隔離属性を削除するターミナルコマンドを掲載している。起動後は読み取り専用の診断を行い、目的の機能カードから案内に従う。国行MacでApple Intelligenceを有効化する手順には、README記載の限定的なSIP設定変更と再起動が含まれる。

## 変更履歴

- 2026-12-24: 初回登録
