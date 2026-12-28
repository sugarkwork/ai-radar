---
name: "Bespoke Synth"
genre: "other"
url: "https://github.com/BespokeSynth/BespokeSynth"
repo: "BespokeSynth/BespokeSynth"
license: "GPL-3.0"
stars: 4814
language: "C++"
created: "2016-08-14"
updated: "2026-12-21"
forks: 313
open_issues: 321
commits_30d: 55
commit_cadence: "daily"
commits_90d: 94
size_kb: 54021
archived: false
flags: ["unverified"]
risk_notes: "README記載の機能・対応環境を独立に実機検証したものではない。iOSではPythonスクリプトモジュールとプラグインホストが利用不可。Androidは初期段階で、同機能が利用不可。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/Y0urDumble/status/2131071249031860433"]
fetched_at: "2026-12-28T10:06:21.786174+00:00"
---

# Bespoke Synth

## 出来ること

- ライブ再生中にパッチを組み立てられるソフトウェアモジュラーシンセ。VST、VST3、LV2のホスティング、Pythonライブコーディング、MIDIおよびOSCコントローラーマッピングをREADMEに記載。Windows、macOS、Linuxに対応するとしている。iOSではパッチの再生・編集・保存が可能だが、Pythonスクリプトモジュールとプラグインホストは利用不可。Androidも再生・編集・保存に対応すると記載される一方、同じくPythonスクリプトモジュールとプラグインホストは利用不可で、対応は初期段階。

## 目的・背景

- 作者が2011年から自分用に開発してきたモジュラーシンセを公開したもの。

## 依存関係

- ソースビルドにはGit、CMake、各OS向けの開発環境や依存パッケージが必要。WindowsはVisual Studio 2019 Community EditionとPython、macOSはXcodeとコマンドラインツール、Linuxは必要パッケージが必要とREADMEに記載。VST2、ASIO、SpaceMouseのビルド機能は各SDKへのアクセスがある場合に有効化できる。

## 実行条件

- READMEはMac、Windows、Linux向けのビルドを案内し、ビルド済み版の配布先として公式サイトとGitHub Releasesを挙げる。iOSビルドにはMac、Xcode、Appleアカウント、iOS 13以降の端末が必要。AndroidビルドにはJDK 17、Android SDK、NDK 27.2.12479018、CMake 3.31.6、Android 7以降の64-bit ARM端末が必要と記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の基本ビルド手順は、リポジトリをcloneし、サブモジュールを初期化してから `cmake -Bignore/build -DCMAKE_BUILD_TYPE=Release`、続けて `cmake --build ignore/build --parallel 4 --config Release` を実行する。生成物は `ignore/build/Source/BespokeSynth_artefacts` に出力される。実際の実行・ビルド成功は確認していない。

## 変更履歴

- 2026-12-28: 初回登録
