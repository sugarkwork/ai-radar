---
name: "Pi4J"
genre: "other"
url: "https://github.com/Pi4J/pi4j"
repo: "Pi4J/pi4j"
license: "Apache-2.0"
stars: 375
language: "Java"
created: "2019-06-18"
updated: "2026-12-14"
forks: 75
open_issues: 37
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 100
size_kb: 26385
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2122494932745396388"]
fetched_at: "2026-12-22T10:32:32.663557+00:00"
---

# Pi4J

## 出来ること

- JavaプログラムからRaspberry PiのI/O機能にアクセスするためのオブジェクト指向APIと実装ライブラリを提供します。READMEは、低レベルのネイティブ統合や割り込み監視を抽象化すると説明しています。

## 目的・背景

- Raspberry PiのI/OをJavaプログラムから利用し、開発者がアプリケーションのロジックに集中できるようにすることを目的としています。電子部品向けドライバーは別リポジトリのpi4j-driversで提供するとREADMEに記載されています。

## 依存関係

- READMEには最小例で依存関係を追加する旨がありますが、利用時に必要な依存関係の具体的な一覧はこのREADME本文から確認できません。

## 実行条件

- READMEによるとPi4J V4以降の利用にはJava 25以降のランタイムが必要です。ビルドにはApache MavenとJava JDK 25を使うと記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの最小LED例では、`Pi4J.newAutoContext()`でコンテキストを作成し、`pi4j.create(PIN_LED)`でLEDを作成します。ループ内でLEDの状態を確認してHIGH/LOWを切り替え、`Thread.sleep(500)`で500ミリ秒待ちます。コード例の実機動作は独立に確認されていません。

## 変更履歴

- 2026-12-22: 初回登録
