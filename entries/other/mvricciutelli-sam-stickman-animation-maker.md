---
name: "SAM - Stickman Animation Maker"
genre: "other"
url: "https://github.com/MvRicciutelli/SAM-Stickman-Animation-Maker"
flags: ["unverified"]
risk_notes: "ソース公開と無料利用の記載はあるが、ソフト本体のライセンス名称や再配布条件は添付READMEでは不明。WindowsのSmartScreenに関する安全性の説明は著者の主張であり、署名や配布物の安全性は確認できない。 GitHub APIでライセンスを確認できていません。"
repo: "MvRicciutelli/SAM-Stickman-Animation-Maker"
stars: 19
forks: 4
open_issues: 0
size_kb: 75700
language: "C++"
created: "2020-06-19"
updated: "2026-12-20"
archived: false
license: "unknown"
commits_30d: 35
commits_90d: 69
commit_cadence: "daily"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/AKhomssi/status/2133721153546097117"]
fetched_at: "2026-12-25T01:32:47.243313+00:00"
---

# SAM - Stickman Animation Maker

## 出来ること

- 棒人間を描画し、親子構造や逆運動学でリグを設定してフレームごとにポーズを編集できる。オニオンスキン、中間フレーム生成、図形ライブラリを備えるとREADMEに記載されている。PNG連番とMotion-JPEG AVIを出力でき、WindowsではMP4にも対応するとされる。Pivot Animatorの.stkとStick Nodesの.nodesを読み書きできるが、書き出し時にテクスチャやグラデーションは単色になる。

## 目的・背景

- 棒人間の2Dアニメーションを作成し、図形を再利用しながらポーズ付けと動画出力を行うためのデスクトップアプリ。READMEによると旧名称はMarionettaPlus。

## 依存関係

- ソースビルドにはQt 6.6.1とqmakeを使用する。WindowsではMinGW 64-bit、Linuxではgcc 64-bitのQtキットが指定されている。FFmpegは追加形式の出力用で任意。LinuxのAppImage実行にはfusermountまたはfusermount3を使用でき、READMEにはFUSEなしでの展開実行方法もある。

## 実行条件

- Windows 10/11 64-bit、またはUbuntu 22.04相当のglibcを備えたx86-64 Linux。LinuxのWayland環境ではXWayland経由で動作するとREADMEに記載されている。日本語などの自然言語対応は不明。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの配布リンクからWindows用SAM-Setup.exeまたはLinux用SAM-x86_64.AppImageを取得する。Windowsではインストーラーに従って起動する。Linuxではchmod +x SAM-x86_64.AppImageで実行権限を付け、./SAM-x86_64.AppImageで起動する。図形を描き、親子関係を設定して各フレームのポーズを編集し、PNG連番または動画を書き出す。

## 変更履歴

- 2026-12-25: 初回登録
