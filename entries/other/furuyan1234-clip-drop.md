---
name: "CLIP Drop"
genre: "other"
url: "https://github.com/FURUYAN1234/clip-drop"
repo: "FURUYAN1234/clip-drop"
license: "unknown"
stars: 0
language: "Python"
created: "2026-11-26"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 13
commit_cadence: "weekly"
commits_90d: 13
size_kb: 25070
archived: false
flags: ["unverified"]
risk_notes: "リポジトリ自体のライセンスは確認できません。READMEが説明するMITライセンスはclipparseとpsdparseのものです。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/FURUYAN123456/status/2132882219018727574"]
fetched_at: "2026-12-26T09:30:43.164377+00:00"
---

# CLIP Drop

## 出来ること

- Windowsで保存済みの`.clip`ファイルを読み取り、ベクター線から編集可能なSVGパスを抽出し、ラスター層の輪郭もSVGにできます。PSDは用紙と絵を別の画像レイヤーにし、対応するグループやレイヤー名・表示状態を引き継ぎます。PNGと、処理内容や近似・代替処理を記録するTXTも出力します。

## 目的・背景

- READMEでは、CLIP STUDIO PAINTがないWindows PCで`.clip`を受け取った場合の確認や、別アプリでの作業に使える可能性を挙げています。作者は習作・ベータ版と説明し、線画3原稿で変換を検証したと報告しています。

## 依存関係

- READMEによると、保存済み`.clip`のレイヤーと画素の読み取りにclipparse 0.2.0、PSD作成にpsdparse 0.13.0を使用します。ベクター線の読み取りはclipfile-rsの公開資料を参照したPython実装で、Windows ZIPにはそのPython実装が含まれると説明されています。

## 実行条件

- README記載の対象はWindows用ツールで、初版の対象は静止画、2,400万画素以内、250レイヤー以内です。変換はローカルで行い、原稿を残して別フォルダーに結果を保存すると説明されています。ブラシ質感、ライブ効果、マスク、テキスト、コマ枠、アニメーションの編集互換には制限があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ソースZIPを展開し、その中の`releases/CLIP-Drop-v0.1.1-win-x64.zip`を新しいフォルダーへ展開します。`CLIP Drop.exe`を起動し、`.clip`ファイルをウィンドウへドロップするかファイル選択で指定します。結果は元原稿の隣に作成されるフォルダーで確認できます。

## 変更履歴

- 2026-12-26: 初回登録
