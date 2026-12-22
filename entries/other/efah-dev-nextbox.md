---
name: "NextBox"
genre: "other"
url: "https://github.com/Efah-Dev/NextBox"
repo: "Efah-Dev/NextBox"
license: "GPL-3.0"
stars: 144
language: "Go"
created: "2026-10-28"
updated: "2026-12-21"
forks: 13
open_issues: 5
commits_30d: 44
commit_cadence: "daily"
commits_90d: 60
size_kb: 8884
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/fhwofjow51260/status/2135007127450141142"]
fetched_at: "2026-12-21T16:09:56.476778+00:00"
---

# NextBox

## 出来ること

- 公式READMEでは、sing-boxを基盤にしたWindows向けGUIプロキシクライアントと説明されている。Clash、sing-box、Base64形式のサブスクリプションに対応し、ルーティング、広告ブロック、グループプロキシ、遅延・速度テスト、ストリーミング等のサービスの利用可否検査、接続経路の表示などを機能として挙げている。これらはREADMEに記載された機能で、独立した実測結果ではない。設定・バックアップ・共有はAndroid版と共通とされる。

## 目的・背景

- READMEによると、NextBoxは開発が停止したNekoBox for PC（nekoray）から発展した独立プロジェクトで、画面を作り直している。sing-boxおよびnekorayの各プロジェクトとの所属・推奨関係はないと明記されている。

## 依存関係

- リリースパッケージにはNextBox-coreが含まれ、READMEではsing-boxを改変したコアと説明されている。NaiveProxy用のネットワークライブラリとしてlibcronet.dllも記載。ソースからビルドする場合はGo 1.25以降、Qt 6.12（MinGW 64-bit、CMake、Ninjaを含む）、Git Bashが必要。翻訳・アイコン・設定項目の変更時のみNode.jsが必要とされる。

## 実行条件

- README記載の配布版は64-bit Windows 10 / 11向け。ポータブル版で、書き込み可能な新しいフォルダーに展開し、NextBox.exeを実行する。設定データはプログラムの隣のconfigフォルダーに保存されるため、READMEはC:\Program Filesへの配置を避けるよう案内している。コード署名はないとREADMEに記載。

対応言語: READMEが挙げるUI言語は簡体字中国語、繁体字中国語、英語。プロキシ機能が処理する自然言語の対応範囲はREADMEから不明。（出典: https://github.com/Efah-Dev/NextBox）
日本語対応: READMEのUI言語一覧に日本語は含まれない。プロキシ機能における日本語の処理可否は不明。（出典: https://github.com/Efah-Dev/NextBox）

## 最短手順

- 公式READMEの案内：1) ReleasesからNextBox-v<バージョン>-windows-x64.zipを取得する。2) 書き込み可能な新しいフォルダーに展開する。3) NextBox.exeを起動する。4) 「节点」ページでサブスクリプションを追加するか、共有リンクをコピーしてCtrl+Vで取り込む。5) ノードを選び、必要なら遅延を測定してから「启动」ページで「连接」を押す。READMEでは接続時にシステムプロキシが自動設定されるとしている。

## 変更履歴

- 2026-12-22: 初回登録
