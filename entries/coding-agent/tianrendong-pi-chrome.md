---
name: "pi-chrome"
genre: "coding-agent"
url: "https://github.com/tianrendong/pi-chrome"
repo: "tianrendong/pi-chrome"
license: "MIT"
stars: 64
language: "JavaScript"
created: "2026-05-13"
updated: "2026-12-11"
forks: 25
open_issues: 3
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 10
size_kb: 832
archived: false
flags: []
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
risk_notes: ""
sources: ["https://x.com/GitTrend0x/status/2132370351682179426"]
fetched_at: "2026-12-26T22:08:16.592392+00:00"
---

# pi-chrome

## 出来ること

- Piから、既存のChromeプロファイル内のページを調べ、クリック、入力、フォーム入力、スクロール、ファイルアップロード、スクリーンショット取得、コンソールログやfetch/XMLHttpRequestの応答確認を行う。Chrome DevTools Protocolのchrome_cdpツールも提供され、デバイスエミュレーション、Cookie、PDF、アクセシビリティツリーなどを扱える。

## 目的・背景

- 既にログインしているChromeプロファイルを使い、サインイン済みアプリやダッシュボードの確認、画面状態の記録などをPiから行うための連携パッケージ。READMEは、決定論的なCIテストにはPlaywrightなど、分離されたブラウザー群にはホスト型サービスを別の用途として挙げている。

## 依存関係

- README記載の要件はPiとGoogle Chrome。初回セットアップ時に同梱Chromeコンパニオン拡張を手動で読み込む。

## 実行条件

- 拡張機能の読み込みにはChromeのDeveloper modeを有効にし、Load unpackedで指定フォルダーを選ぶ。自動で拡張ページを開きFinderにフォルダーを表示してパスをコピーする処理はmacOSのみ。Windows/Linuxではパスを手動でコピーしてchrome://extensionsを開く。PiのChromeツールを使う前にセッションごとに/chrome authorizeで許可する。既定の許可時間は15分。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. `pi install npm:pi-chrome`を実行してPiを起動する。Piが起動中なら先に`/reload`を実行。2. Piで`/chrome onboard`を実行し、表示された拡張フォルダーをChromeのDeveloper modeからLoad unpackedで読み込む。3. Piで`/chrome authorize`、続けて`/chrome doctor`を実行し接続を確認する。作業後は`/chrome revoke`で許可を取り消す。

## 変更履歴

- 2026-12-26: 初回登録
