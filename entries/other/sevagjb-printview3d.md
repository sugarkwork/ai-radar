---
name: "PrintView3D"
genre: "other"
url: "https://github.com/sevagjb/PrintView3D"
repo: "sevagjb/PrintView3D"
license: "MIT"
stars: 59
language: "Python"
created: "2026-10-19"
updated: "2026-12-24"
forks: 3
open_issues: 1
commits_30d: 47
commit_cadence: "daily"
commits_90d: 47
size_kb: 80998
archived: false
flags: ["unverified"]
risk_notes: "READMEは途中で切れており、依存関係や一部の実行条件は確認できない。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2136260066902950313"]
fetched_at: "2026-12-25T11:44:51.057570+00:00"
---

# PrintView3D

## 出来ること

- READMEによると、STL、3MF、G-code（PrusaのBG-codeを含む）、FreeCAD、STEP、OBJ、PLY、OFF、glTF/GLBを表示し、モデル寸法や形式ごとの情報を確認できる。G-codeではツールパスを種類別に色分けし、レイヤー表示、印刷時間、フィラメント使用量を表示する。ワンクリックで対応スライサーへファイルを開ける。メッシュ検査、計測、ZIP内の3Dファイル表示にも対応すると記載。

## 目的・背景

- READMEは、Microsoft 3D Viewerの終了後にWindowsで使えるビューアが不足していること、Linux向けにも良いビューアがなかったことを開発背景として挙げ、3Dプリント用モデルとスライス済みG-codeをまとめて確認してスライサーへ送る用途を説明している。

## 依存関係

- READMEでは、通常利用にPythonなどの別ソフトは不要と説明。FreeCADファイルの3D表示・変換にはインストール済みFreeCADを利用し、STEP表示にもFreeCADを使う。

## 実行条件

- README記載の配布形式はWindows 10/11、Linux 64-bit x86-64、macOS 14.4以降（Apple silicon M1以降またはIntel、いずれもbeta）。各OSのインストーラー／AppImage／DMGが案内されている。言語は英語、アラビア語、オランダ語、ドイツ語、フランス語、スペイン語、ルーマニア語、簡体字中国語。

対応言語: READMEが挙げるUI言語は英語、アラビア語、オランダ語、ドイツ語、フランス語、スペイン語、ルーマニア語、簡体字中国語。（出典: https://github.com/sevagjb/PrintView3D）
日本語対応: READMEのUI言語一覧に日本語の記載はない。日本語UIの対応可否はREADMEから確認できない。（出典: https://github.com/sevagjb/PrintView3D）

## 最短手順

- 利用OSに対応するファイルをGitHubの最新リリースから入手する。WindowsはSetup.exeを起動してNext → Install → Finish。Linuxはx86-64 AppImage、macOSは該当するApple SiliconまたはIntelのDMGを使う。起動後、対象ファイルを開き、スライサーへ送る場合はワンクリックボタン（またはCtrl+P）を使う。

## 変更履歴

- 2026-12-25: 初回登録
