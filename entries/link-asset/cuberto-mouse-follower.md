---
name: "Cuberto Mouse Follower"
genre: "link-asset"
url: "https://github.com/Cuberto/mouse-follower"
repo: "Cuberto/mouse-follower"
license: "MIT"
stars: 831
language: "JavaScript"
created: "2022-03-29"
updated: "2026-08-31"
forks: 68
open_issues: 26
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 61
archived: false
flags: []
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
risk_notes: ""
sources: ["https://x.com/awe0_io/status/2135597067469025577"]
fetched_at: "2026-12-24T05:50:04.629254+00:00"
---

# Cuberto Mouse Follower

## 出来ること

- ウェブページ上でマウスカーソルを追従表示し、速度やイージング、傾きなどを設定できる。状態に応じた表示変更、テキスト表示、カーソルの表示・非表示を実装する方法もREADMEに記載されている。画像・動画を含むメディア状態も設定項目として説明されている。

## 目的・背景

- ウェブサイトに滑らかなカーソル演出を加えるためのJavaScriptライブラリとして公開されている。

## 依存関係

- READMEではGSAP v3を依存ライブラリとして挙げ、Mouse Followerの利用に必要としている。

## 実行条件

- JavaScriptのウェブプロジェクトでnpmまたはCDNから利用する手順がある。CDN例ではGSAP 3.10.4を先に読み込む。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: 不明（確認資料に明記なし）。
商用利用: 不明（確認資料に明記なし）。
クレジット表記: 不明（確認資料に明記なし）。
対応ファイル形式: 不明（確認資料に明記なし）。

## 最短手順

- npmの場合は `npm install gsap --save` と `npm install mouse-follower --save` を実行し、`MouseFollower` と `gsap` を読み込む。`MouseFollower.registerGSAP(gsap);` の後に `new MouseFollower()` で初期化する。カーソル用スタイルもメインのSCSSに読み込む。CDN利用時はGSAPを先に読み込み、Mouse FollowerのCSSとJSを読み込んで `new MouseFollower()` を呼び出す。

## 変更履歴

- 2026-12-24: 初回登録
