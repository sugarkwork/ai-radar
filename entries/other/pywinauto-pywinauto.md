---
name: "pywinauto"
genre: "other"
url: "https://github.com/pywinauto/pywinauto"
repo: "pywinauto/pywinauto"
license: "BSD-3-Clause"
stars: 6522
language: "Python"
created: "2015-05-25"
updated: "2026-11-08"
forks: 813
open_issues: 527
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 100
size_kb: 146035
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/Ryrenz/status/2124307374273864003"]
fetched_at: "2026-12-26T16:58:49.074218+00:00"
---

# pywinauto

## 出来ること

- Microsoft WindowsのGUIをPythonから自動化するライブラリ。マウス・キーボード操作に加え、コントロールからテキストデータを取得できる。Win32 API（既定のbackend="win32"）とMicrosoft UI Automation（backend="uia"）に対応する。READMEにはNotepadを起動してメニューを操作し、テキストを入力する例と、Explorerで項目やプロパティ画面を操作する例が掲載されている。

## 目的・背景

- GUI自動化を通じてWindowsのウィンドウやコントロールへ操作を送るためのPythonモジュール群。READMEは趣味のプロジェクトと説明している。投稿者が挙げた「APIのない旧式業務ソフト」などの個別利用場面や、画面位置が変わっても動くという効果は、ここでは独立に確認していない。

## 依存関係

- README記載の手動インストール依存関係は、Windowsではpywin32とcomtypes、Linuxではpython-xlib。コントロールの画像取得メソッドcapture_as_image()にはPillowが任意で必要。pipまたはcondaでの導入コマンドもREADMEに記載されている。

## 実行条件

- READMEではMicrosoft Windows GUIの自動化を説明し、Win32 APIとUI Automationのbackendを挙げている。Linuxについて記載されているのはmouse・keyboard入力エミュレーション用モジュールとpython-xlib依存関係で、Windows GUI自動化全体がLinuxで動作するとはREADMEから確認できない。Explorerの例には、スクリプトをAdministratorとして実行するよう注意書きがある。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのpip導入例は `pip install -U pywinauto`。基本例では `from pywinauto.application import Application` の後、`Application().start("notepad.exe")` でNotepadを起動し、`app.UntitledNotepad.menu_select("Help->About Notepad")` などで操作する。これはREADME掲載手順であり、ここで実機実行はしていない。

## 変更履歴

- 2026-12-26: 初回登録
