---
name: "apkscope"
genre: "other"
url: "https://github.com/suffixing/apkscope"
flags: ["unverified"]
risk_notes: "性能比較と解析結果は作者の報告。提供されたREADMEの範囲では測定条件、OS別対応、ビルド依存関係の詳細を確認できない。"
repo: "suffixing/apkscope"
stars: 32
forks: 4
open_issues: 15
size_kb: 1298
language: "Rust"
created: "2026-10-30"
updated: "2026-12-10"
archived: false
license: "Apache-2.0"
commits_30d: 79
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/BIGBULLapp/status/2121375920606847071"]
fetched_at: "2026-12-21T06:47:46.731011+00:00"
---

# apkscope

## 出来ること

- 作者によれば、APKのJava逆コンパイル、クラスやメソッドの参照調査、URL検索、リソースの閲覧、APK差分比較、再署名に対応する。CLI、ネイティブビューアー、MCPサーバーとしての利用も説明されている。READMEには複数アプリの解析例が掲載されている。

## 目的・背景

- Androidアプリのコード、通信先、権限、リソースを照合し、アプリの挙動を調査するためのツール。作者はJavaランタイム不要の単一実行ファイルとして紹介している。暗号化されたスクリプトの挙動など、掲載例から判断できない部分もある。

## 依存関係

- 作者はJavaランタイム不要と説明している。その他のビルド時・実行時依存関係は提供されたREADMEの範囲では不明。

## 実行条件

- READMEの例ではAPKまたはXAPKのファイルパスを指定する。OS別の対応条件や動的解析に必要な環境の詳細は提供範囲では不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの掲載例に従い、手元の解析対象APKを指定する。

1. `apkscope decompile app.apk com.example.MainActivity` でクラスを指定する。
2. `apkscope decompile app.apk com.example.MainActivity --method onCreate` でメソッドを絞る。
3. `apkscope resource app.apk res/xml/network_security_config.xml` で該当リソースを確認する。

クラス名とリソースパスは対象APKに合わせて変更する。

## 変更履歴

- 2026-12-21: 初回登録
