---
name: "Koi Farm"
genre: "other"
url: "https://github.com/jobtalle/Koi"
repo: "jobtalle/Koi"
stars: 416
forks: 63
open_issues: 21
size_kb: 102314
language: "JavaScript"
created: "2020-04-11"
updated: "2026-11-21"
archived: false
license: "unknown"
commits_30d: 0
commits_90d: 1
commit_cadence: "stale"
flags: ["unverified"]
risk_notes: "GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2126337757123375164"]
fetched_at: "2027-01-01T19:34:14.116047+00:00"
---

# Koi Farm

## 出来ること

- 鯉の繁殖ゲーム。READMEにはElectronバイナリのビルド手順と、HTML・CSS・JavaScriptコンテンツの圧縮手順が記載されている。

## 目的・背景

- ゲームのソースコードを公開し、プルリクエストでの貢献や翻訳提案を受け付けている。

## 依存関係

- ビルドにはNode.js、Python 3、npmでインストールするパッケージが必要。HTML・CSS・JavaScriptの圧縮に使うsquish.pyはサブモジュールとして含まれ、ビルド前に取得しておく必要がある。

## 実行条件

- READMEにはWindows 32/64ビット、Linux 64ビット、Mac 64ビット向けのElectronビルドコマンドが記載されている。圧縮後のrelease.htmlを実行する場合はaudio、font、svg、languageディレクトリとfavicon.ico、manifest.jsonが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- squish.pyサブモジュールを取得し、Node.jsとPython 3を用意してnpm iを実行する。続けて対象OSのnpm run build-*コマンドを実行する。バイナリを作らず圧縮だけ行う場合はnpm run compressを実行する。

## 変更履歴

- 2027-01-01: 初回登録
