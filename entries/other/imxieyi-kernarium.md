---
name: "Kernarium"
genre: "other"
url: "https://github.com/imxieyi/Kernarium"
repo: "imxieyi/Kernarium"
license: "GPL-2.0"
stars: 3396
language: "C++"
created: "2026-11-07"
updated: "2026-12-01"
forks: 363
open_issues: 15
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 85732
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿文はAndroidシミュレーターがTestFlightで公開中と述べるが、READMEではAndariumはApp Storeから削除され、現在App Storeで入手できないと記載。 投稿文の「AndroidシミュレーターがTestFlightで公開中」という記述は、READMEの「App Storeから削除され、現在ダウンロードできない」という説明と食い違う。READMEではAltStoreまたはSideStoreによるサイドロード手順を案内している。Docker、Linuxデスクトップ、Wine/Proton、Androidなどの動作・速度は作者の説明であり、独立した実機検証結果ではない。汎用Linuxアプリは開発初期で、リリース可能な状態ではないとREADMEに記載。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/awe0_io/status/2120733790213697768"]
fetched_at: "2026-12-05T12:28:08.511996+00:00"
---

# Kernarium

## 出来ること

- READMEによると、User-mode Linuxカーネルをarm64ネイティブコードにコンパイルし、iOSランタイムフレームワークにリンクして動作させる。AndariumはKernariumランタイムを使うAndroidエミュレーターアプリとして説明されている。CPU命令はarm64、arm32、x86_64のゲストに対応すると記載。Dockerコンテナ、Linuxデスクトップ、Wine/Proton、Androidシステムも実行可能と作者は説明しているが、独立した検証結果ではない。

## 目的・背景

- READMEは、実カーネルとユーザー空間エミュレーターを組み合わせ、フルシステムエミュレーターとユーザー空間のみのエミュレーターの中間に位置する構成として紹介している。

## 依存関係

- READMEに明記された構成要素は、User-mode Linux、ユーザー空間プログラム向けのiSH形式のスレッド型インタープリター、GPU変換レイヤーKosmicKrisp。Androidシステムイメージのビルドには、強力なリモートx86_64 Linuxビルドマシンが必要とされる。

## 実行条件

- AndariumのサイドロードにはiOS 26以降が必要。READMEによると、AltStoreまたはSideStoreを利用でき、無料Apple IDでは7日ごとにアプリの更新が必要。JITは任意。汎用LinuxアプリKernariumは開発初期で、まだリリース可能な状態ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Andariumを手動で導入する場合、READMEの案内は次のとおり。1) リリースからAndarium-<version>.ipaを端末にダウンロードする（約1 GB）。2) AltStoreまたはSideStoreの「My Apps」で「+」をタップし、IPAを選択する。別の方法として、AltStoreまたはSideStoreにソース https://raw.githubusercontent.com/imxieyi/Kernarium/main/sideload/source.json を追加する手順も記載されている。

## 変更履歴

- 2026-12-05: 初回登録
