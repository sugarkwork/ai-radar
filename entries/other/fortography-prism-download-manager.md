---
name: "Prism"
genre: "other"
url: "https://github.com/FortoGraphy/prism-download-manager"
flags: ["unverified"]
risk_notes: "インストーラーは署名されていないとREADMEに明記されている。速度最大15倍は作者による接続単位の帯域制限下での測定結果。実インターネットの掲載測定では回線速度が上限となっている。外部依存パッケージの詳細は取得範囲では不明。"
repo: "FortoGraphy/prism-download-manager"
stars: 6496
forks: 355
open_issues: 66
size_kb: 113990
language: "Rust"
created: "2026-10-15"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 66
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/Manorgw/status/2135536364297044093"]
fetched_at: "2026-12-23T10:03:57.705829+00:00"
---

# Prism

## 出来ること

- READMEによると、最大32接続での分割ダウンロード、再開時のファイル変更確認、ブラウザー連携、動画のMP4保存・MP3抽出、BitTorrent・マグネットリンク、Hugging Faceモデルの取得とSHA-256照合に対応する。キューの予約、速度制限、完了後のシャットダウンも提供するとされる。

## 目的・背景

- 複数接続への分割と再開機能を備えたオープンソースのダウンロード管理ソフト。README掲載の速度向上は接続ごとに帯域制限のあるサーバーでの結果で、回線全体の上限を超えるものではない。

## 依存関係

- ブラウザー連携には対応拡張機能が必要。READMEは動画対応サイト一覧としてyt-dlpの一覧を参照している。電話とのPrism Send連携にはLocalSendを使用すると説明している。ビルド依存関係は取得範囲に記載がない。

## 実行条件

- 配布対象はWindows 10/11 x64、macOS 11以降のApple Silicon・Intel、Linux amd64/x86_64。Linux向けにdeb、rpm、AppImageを案内。インストーラーはコード署名されていないと記載されている。

対応言語: UIの言語選択として英語、ベンガル語、チェコ語、ドイツ語、ギリシャ語、スペイン語、フランス語、アルメニア語、イタリア語、インドネシア語、日本語、ポーランド語、ブラジルポルトガル語、トルコ語、ベトナム語、簡体字・繁体字中国語、アラビア語、ペルシア語を列挙。（出典: https://github.com/FortoGraphy/prism-download-manager）
日本語対応: READMEは日本語をUIの選択言語として明記。（出典: https://github.com/FortoGraphy/prism-download-manager）

## 最短手順

- 1. GitHubの最新リリースからOSとCPUに合う配布物を選ぶ。
2. READMEのインストール案内に従って起動する。
3. Chromium系対応ブラウザーではREADMEのChrome Web Storeリンクから拡張機能を追加し、アイコンを固定する。
4. Connected表示を確認する。設定からはSettings → Browser integrationを開く。Firefoxはブラウザー拡張ガイドを参照する。

## 変更履歴

- 2026-12-23: 初回登録
