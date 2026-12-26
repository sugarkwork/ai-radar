---
name: "zerorgb"
genre: "other"
url: "https://github.com/sao-coding/zerorgb"
repo: "sao-coding/zerorgb"
license: "AGPL-3.0"
language: "Rust"
created: "2026-12-05"
updated: "2026-12-25"
forks: 3
open_issues: 2
commits_30d: 54
commit_cadence: "daily"
commits_90d: 54
size_kb: 9463
archived: false
flags: ["unverified"]
risk_notes: "READMEはLinux x64向けパッケージにも触れている一方、冒頭の製品説明はWindows向けとしている。Linuxでの機能範囲はREADMEが案内する別資料に委ねられており、ここでは確認できない。投稿にあるASUS/MSI製品全般への対応や、スリープ復帰後の復元などは機器・プラグインごとの条件を含め独立確認していない。"
stars: 53
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/fhwofjow51260/status/2136454665579708609"]
fetched_at: "2026-12-26T02:48:43.752132+00:00"
---

# zerorgb

## 出来ること

- RGB照明の制御を中心に、対応プラグインを通じて照明、対応機器のファン曲線、LCD画面を操作できる。READMEには55種類の内蔵エフェクト、対応キーボードのキー単位の照明、MQTT・Home Assistant連携、HTTP/WebSocket API、CLIも記載されている。アプリにはプラグインが同梱されず、対応機器に応じてアプリ内のストアから導入する。

## 目的・背景

- READMEは、照明制御を中心に据え、機器ごとの対応をプラグインで提供する軽量なハードウェア制御アプリとして説明している。ウィンドウを閉じるとWebViewを破棄し、約5 MBのトレイプロセスで照明・ファン曲線・LCD表示を継続し、スリープ復帰後に設定を復元するとREADMEは述べる。このメモリ量と復元動作はREADME上の説明で、独立測定ではない。

## 依存関係

- 開発手順にはRust（rustup経由）、WindowsではVisual Studio Build Toolsの「Desktop development with C++」ワークロード、Node.js 20以降が記載されている。Git Bashはプラグイン確認スクリプトの実行に使う。通常利用時の全依存関係はREADMEの記載だけでは確定できない。

## 実行条件

- READMEの配布物にはWindows x64向けインストーラー、ポータブル版、CLI版がある。開発環境はWindows 10/11 x64。Linux x64向けにはdeb、rpm、AppImageも案内されている。RAM RGB、CPU温度、マザーボードのファン速度にはPawnIOと管理者権限が必要とREADMEに記載されている。対応機器や利用できる機能はプラグインによって異なる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの案内に従い、公式リポジトリのReleasesから対象OS向け配布物を取得して起動する。プラグインが必要な場合は、アプリ内の「Plugins → Store」から機器に合うものを導入する。ソースからの開発起動はREADMEに別途記載された前提条件とPowerShell手順が必要。

## 変更履歴

- 2026-12-26: 初回登録
