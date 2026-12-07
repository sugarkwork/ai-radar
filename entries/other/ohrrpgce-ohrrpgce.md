---
name: "OHRRPGCE (Official Hamster Republic RPG Construction Engine)"
genre: "other"
url: "https://github.com/ohrrpgce/ohrrpgce"
repo: "ohrrpgce/ohrrpgce"
license: "unknown"
language: "FreeBASIC"
archived: false
flags: ["unverified"]
risk_notes: "投稿文の「Web・Androidビルド」「クロスプラットフォーム」の説明はREADMEで確認できる一方、実機での動作や投稿記載の試験状況は独立確認していない。READMEのWeb記述はEmscriptenとEmscripten対応FreeBASICのforkを要求する。 GitHub APIでライセンスを確認できていません。"
stars: 105
forks: 23
open_issues: 335
size_kb: 146816
created: "2019-07-09"
updated: "2026-12-05"
commits_30d: 11
commits_90d: 18
commit_cadence: "weekly"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/dextune/status/2120901936228536522"]
fetched_at: "2026-12-07T20:40:59.282670+00:00"
---

# OHRRPGCE (Official Hamster Republic RPG Construction Engine)

## 出来ること

- RPG制作エンジン。READMEによると、作成した.RPGファイルは自由に配布でき、ゲームの著作権は制作者が保持する。READMEはWin32、GNU/Linux、OSX、Android向けのx86、x86_64、ARMをテスト済みと記載している。Web向けのビルド要件も記載されている。

## 目的・背景

- 既存ゲームとの互換性を保ちながら、コードの整理や新機能の追加を歓迎するとREADMEに記載されている。

## 依存関係

- README記載の基本的なコンパイル要件はFreeBASIC（推奨1.08.0、最低1.04.0）、Python、SCons。HSpeakのビルドにはEuphoria 4.0以降が必要。OSX、Android、Webでは別途バージョンやfork等の条件がある。

## 実行条件

- READMEはWin32、GNU/Linux、OSX、Android向けビルドを記載。AndroidはFreeBASIC 1.06以降のforkとohrrpgce forkのsdl-androidが必要。WebビルドはSCons、Emscripten、Emscripten対応FreeBASIC forkが必要で、テストにはfile://ではなくローカルWebサーバーを使う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの手順: ソースを新しいフォルダに展開し、FreeBASIC、必要ならPython 3、SConsを用意する。`scons --help`でビルドオプションを確認し、`scons`でデバッグ版のGameとCustomをビルド、`scons release=1`でリリース版をビルドする。Unixでは`scons install`でインストールでき、`linux/ohrrpgce.py`で.debパッケージを作成できる。

## 変更履歴

- 2026-12-07: 初回登録
