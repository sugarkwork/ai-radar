---
name: "KeeMap Blender Rig Retargeting Addon"
genre: "3d-motion"
url: "https://github.com/nkeeline/Keemap-Blender-Rig-ReTargeting-Addon"
repo: "nkeeline/Keemap-Blender-Rig-ReTargeting-Addon"
license: "GPL-3.0"
stars: 159
language: "Python"
created: "2020-10-11"
updated: "2023-02-27"
forks: 28
open_issues: 8
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 8365
archived: false
flags: ["unverified"]
risk_notes: "READMEはBlender 3.3.1でテスト済みとしています。より新しいBlender版での互換性は不明です。映画制作パイプラインでの利用実績や対応リグの範囲は作者の記述で、独立確認されていません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/oimatrixioYT/status/2138272498718228634"]
fetched_at: "2027-01-01T12:49:39.122746+00:00"
---

# KeeMap Blender Rig Retargeting Addon

## 出来ること

- Blender内で、ソースリグのボーンから別のリグのボーンへ位置・回転・スケールを転送するアドオンです。ボーンごとに転送内容やオフセットを設定し、マッピングをファイルに保存・読み込みできます。フレーム範囲とキーフレーム間隔を指定してアニメーションを転送する手順もREADMEにあります。

## 目的・背景

- 作者は、異なる構造のリグ間でアニメーションを移し、転送先リグの必要なボーンだけにキーを作成する手作業を補助する目的を説明しています。映画制作パイプラインで利用したという記述は作者の報告です。

## 依存関係

- READMEに外部依存関係の記載はありません。

## 実行条件

- READMEではBlender 3.3.1でテスト済みとされています。新しいBlender版での互換性はREADMEから確認できません。アドオンのUIはPose Modeで表示する必要があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから最新のアドオンZIPを入手し、Blenderの Edit → Preferences → Add-ons → Install からZIPを選び、有効化します。ソースと転送先のリグを同じblendファイルに用意し、Object Modeで両方を選択してPose Modeに切り替えます。READMEのQuick Startに従ってソース・転送先リグとボーンを指定し、ボーンマッピングを作成・保存します。TestまたはTest Allで転送を確認し、必要ならTransfer Animationの開始フレーム、サンプル数、キーフレーム間隔を設定して転送します。ソースツリー全体をZIPにしたものではなく、ReleasesのアドオンZIPを使うようREADMEに記載されています。

## 変更履歴

- 2027-01-01: 初回登録
