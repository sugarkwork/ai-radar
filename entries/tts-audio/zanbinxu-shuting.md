---
name: "ShuTing"
genre: "tts-audio"
url: "https://github.com/zanbinxu/shuting"
repo: "zanbinxu/shuting"
license: "MIT"
stars: 172
language: "TypeScript"
created: "2026-09-18"
updated: "2026-09-18"
forks: 13
open_issues: 1
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 3772
archived: false
flags: ["unverified"]
risk_notes: "READMEではスキャン版PDF（文字層なし）とHUFF/CDIC圧縮MOBIは未対応とされている。README中の性能・実測値はプロジェクト作者の報告で、独立検証は未確認。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Chenfacai0/status/2124438235871166719"]
fetched_at: "2026-12-26T23:21:50.236014+00:00"
---

# ShuTing

## 出来ること

- ローカルの電子書籍を読み上げ、読書位置と聴取位置を別々に保存する。READMEではEPUB、TXT、PDF、MOBI、AZW3に対応し、逐句朗読、追従ハイライト、自動スクロール、速度調整、書籍全体のMP3出力を機能として挙げている。PDFは文字層のあるものが対象で、スキャン版は未対応。HUFF/CDIC圧縮MOBIも未対応。これらの機能・性能記述はREADMEにある作者側の説明であり、独立検証ではない。

## 目的・背景

- 書籍ファイル、読書・聴取位置、注釈、音声キャッシュ、MP3をローカルに保管する、聴くことを中心にした電子書籍リーダーとして説明されている。

## 依存関係

- READMEのソース実行手順ではNode.js 22.6以上とnpm installを案内。Electronデスクトップ起動にはnpm run install:electronでElectronランタイムを取得する手順がある。便携版はNode.jsのインストール不要と説明されている。

## 実行条件

- ソースからはリポジトリを取得して依存関係をインストールし、npm run devでブラウザー実行できる。Electronウィンドウで起動する手順も掲載。便携版はリリースからZIPを取得して展開し、Windowsの起動用CMDファイルを実行する案内。READMEにはNode.js 22.6以上が必要と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソース実行の場合、README記載の手順は `git clone https://github.com/ZanbinXu/shuting.git`、`cd shuting`、`npm install`、`npm run dev`。初回起動後、サイドバーで電子書籍フォルダーをライブラリのルートに指定して再スキャンする。

## 変更履歴

- 2026-12-26: 初回登録
