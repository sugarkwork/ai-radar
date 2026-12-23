---
name: "browser-remote-desktop"
genre: "other"
url: "https://github.com/uma0v0/browser-remote-desktop"
repo: "uma0v0/browser-remote-desktop"
license: "MIT"
stars: 1
language: "Python"
created: "2026-12-22"
updated: "2026-12-23"
forks: 0
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 173
archived: false
flags: []
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
risk_notes: ""
sources: ["https://x.com/KOF97AI/status/2135632725629620291"]
fetched_at: "2026-12-23T14:59:22.202561+00:00"
---

# browser-remote-desktop

## 出来ること

- 公式READMEによると、Windows PCの画面をChromeやiPad・iPhoneのSafariなどで表示し、マウス・キーボード・タッチで操作できます。複数モニターの切り替え、PC音声の再生、画質と15/30/60fpsの切り替え、日本語入力、任意の4桁PIN、Tailscale経由のHTTPS接続に対応すると説明されています。ブラウザーや端末によって使えない機能があり、対応条件はREADMEの表を参照してください。

## 目的・背景

- PC側でPythonサーバーを起動し、操作側はブラウザーでURLを開く方式です。READMEは、アプリを操作側端末にインストールせずに使えること、外部接続時はルーターのポートを開放せずVPNを使うことを案内しています。作者の説明では、画面の変化した部分だけを送り、GPUのDesktop Duplicationが使えない場合はCPU撮影に切り替えます。

## 依存関係

- READMEに挙げられた主なライブラリは aiohttp、mss、Pillow、pynput、numpy、PyAudioWPatch、dxcam です。各ライブラリのライセンスはそれぞれの条件に従うと記載されています。

## 実行条件

- サーバー側はWindows 10/11とPython 3.10以上が必要です。操作側は最近のChrome、Edge、Safari、Firefoxなどのブラウザーを利用します。外部から接続する場合はPCと操作端末の両方にTailscaleを入れ、同じアカウントでログインする手順が示されています。

対応言語: READMEは日本語入力に対応すると説明し、iPad/iPhoneのキーボードで変換した文字を送れるとしています。その他の自然言語の対応範囲は資料から確認できません。（出典: https://github.com/uma0v0/browser-remote-desktop）
日本語対応: 日本語入力に対応するとREADMEに記載。iPad/iPhoneのキーボードで変換した文字を送る機能として説明されています。（出典: https://github.com/uma0v0/browser-remote-desktop）

## 最短手順

- 1. リポジトリをダウンロードして任意のフォルダーに置きます。2. Windows PCで `start.bat` をダブルクリックします。必要なライブラリが自動で入り、サーバーが起動するとREADMEにあります。3. 黒い画面に表示されたURLを、操作端末のブラウザーで開きます。初回のファイアウォール確認では「プライベート ネットワーク」だけを許可するよう案内されています。外部接続はREADMEのTailscale手順に従い、インターネットへ直接公開しないでください。

## 変更履歴

- 2026-12-23: 初回登録
