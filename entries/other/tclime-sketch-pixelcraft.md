---
name: "PixelCraft"
genre: "other"
url: "https://github.com/tclime-sketch/PixelCraft"
repo: "tclime-sketch/PixelCraft"
license: "MIT"
language: "Rust"
stars: 5
forks: 0
open_issues: 0
size_kb: 297
created: "2026-12-20"
updated: "2026-12-21"
archived: false
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
flags: []
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
risk_notes: ""
sources: ["https://x.com/dextune/status/2138213513524916291"]
fetched_at: "2026-12-31T06:54:40.828608+00:00"
---

# PixelCraft

## 出来ること

- Windows・Linux向けのピクセルアート／スプライトアニメーション編集ソフト。READMEによると、Asepriteの`.ase`／`.aseprite`を読み込み、ラスターレイヤー、フレーム、パレット、タイミングを扱える。タイルの端をまたぐ描画と反復グリッドのライブプレビュー、名前付きフレーム範囲、範囲ごとの書き出しに対応。アニメーションWebP・APNG、PNGストリップ、Godot・Unity向けスプライトシートなどを出力できる。

## 目的・背景

- READMEは、描画キャンバス、パレット、レイヤー、アニメーションタイムラインをまとめたネイティブのスプライト制作環境として紹介している。

## 依存関係

- ビルドにはRust stable 1.88以降が必要。Windowsのソースビルドではx64 MSVC Rustツールチェーン、Visual Studio Build Tools（Desktop development with C++およびWindows SDK）、Python 3、PowerShell 7が必要。Linuxの開発パッケージ一覧はREADMEからリンクされたGUIDE.mdを参照する。

## 実行条件

- README記載の配布物はWindows x64 ZIPとLinux x86_64 AppImage。Windows 10/11ではデスクトップOpenGL対応グラフィックスドライバーが必要。Linux AppImageはglibc 2.43以降でビルドされており、FUSEが使えない場合は`--appimage-extract-and-run`を指定する。LinuxでもデスクトップOpenGL環境が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのQuick startでは、起動時にキャンバスサイズを選び、Bキーで鉛筆を選択して描画する。タイムラインの`+ Frame`または`Duplicate`でフレームを追加し、フレームごとの時間を設定してアニメーションを確認する。Studio → Animation tagsで範囲と再生方式を設定し、プロジェクトを保存後、Exportから形式を選ぶ。

## 変更履歴

- 2026-12-31: 初回登録
