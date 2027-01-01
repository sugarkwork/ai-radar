---
name: "WeFlow（WeFlow-Lite）"
genre: "other"
url: "https://github.com/hicccc77/WeFlow"
repo: "hicccc77/WeFlow"
license: "unknown"
stars: 17474
language: "TypeScript"
created: "2026-01-07"
updated: "2026-12-20"
forks: 1124
open_issues: 208
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 13
size_kb: 27178
archived: false
flags: ["unverified"]
risk_notes: "READMEはチャットデータを外部送信しないと説明しているが、独立した動作検証は未実施。投稿文の2026-12-20更新時点の内容は、READMEだけでは個別に確認できない。ライセンスはCC BY-NC-SA 4.0で、READMEはソフトウェアを永久無料、再販売禁止とも記載している。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/leaf_sanren/status/2138270129632735388"]
fetched_at: "2027-01-01T02:57:50.021362+00:00"
---

# WeFlow（WeFlow-Lite）

## 出来ること

- WeFlow（WeFlow-Lite）は、微信チャット履歴のローカル閲覧、エクスポート、年次レポートおよび二者間統計レポートを行うデスクトップアプリ。画像、音声、動画、絵文字、ファイルなどのメディアをローカルで整理・エクスポートできるとREADMEに記載されている。READMEはデータ解析・検索・統計・エクスポートを本機内で行い、チャットデータやプライバシー情報をアップロードしないと説明している。

## 目的・背景

- 微信のチャット履歴とメディアを端末内で扱い、個人の年次統計や二者間の交流統計を作成する用途。ローカル処理によるプライバシー保護をREADMEが掲げている。

## 依存関係

- 開発環境としてNode.js 24、リポジトリ指定のpnpm、grpcio-toolsを導入したPythonが必要とREADMEに記載。実行時の依存関係はREADMEに詳述されていない。

## 実行条件

- README記載の配布対象はWindows 10/11 x64、macOS Apple Silicon（arm64）、Linux x64。初回利用時はPC版微信にログインした状態で、画面の案内に従ってアカウント接続と画像キー取得を行う。Intel Mac向けの事前ビルドはREADMEの配布一覧に記載されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから利用OS向けのインストーラーまたはアーカイブを取得し、同梱の`.sha256`ファイルでSHA-256を照合する。Windowsはセットアップを実行、macOSはアプリをApplicationsへ移動、Linuxは展開後に実行ファイルを起動する。初回はPC版微信をログイン状態にして、アプリ内の案内に従い接続と画像キー取得を行う。

## 変更履歴

- 2027-01-01: 初回登録
