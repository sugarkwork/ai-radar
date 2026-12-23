---
name: "rbfx"
genre: "other"
url: "https://github.com/rbfx/rbfx"
flags: ["unverified"]
risk_notes: "開発中でC++ APIは変更されやすい。モバイル・Webの追加ビルド手順はREADMEに具体的な記載がない。"
repo: "rbfx/rbfx"
stars: 1066
forks: 177
open_issues: 76
size_kb: 362992
language: "C++"
created: "2016-03-20"
updated: "2026-12-22"
archived: false
license: "MIT"
commits_30d: 25
commits_90d: 43
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2122857319289803053"]
fetched_at: "2026-12-23T09:18:39.369675+00:00"
---

# rbfx

## 出来ること

- Urho3Dの実験的フォーク。C++ライブラリとして3Dゲームやアプリケーションを開発できる。サンプル構成では同じコードをエディターと単独実行の両方で使用できるとREADMEは説明する。

## 目的・背景

- コードの実行を開発者が制御し、既存プロジェクトの依存ライブラリとして組み込める設計。開発中で、C++ APIの互換性は保証されない。

## 依存関係

- デスクトップのソースビルドにはCMakeを使用する。macOS・iOSでVulkanを使う場合はMoltenVKの追加設定が必要。完全な依存関係一覧はREADMEにない。

## 実行条件

- Windows、Linux、macOS、iOS、Android、Webをサポートするとされる。配布バイナリはReleaseまたはRelWithDebInfoを推奨。Debug版には追加依存関係が必要な場合がある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- デスクトップで試す場合は[Empty Project](https://github.com/rbfx/empty-project)を選び、CMakeで構成してビルドする。エディターとの共通コード構成を試す場合は[Sample Project](https://github.com/rbfx/sample-project)を参照する。[最新ビルド](https://github.com/rbfx/rbfx/releases/tag/latest)のSDKを利用する方法もある。

## 変更履歴

- 2026-12-23: 初回登録
