---
name: "GameRig"
genre: "3d-motion"
url: "https://github.com/Arminando/GameRig"
repo: "Arminando/GameRig"
flags: ["unverified"]
risk_notes: "READMEによると、開発対象はBlender 4.5.4 LTSおよび5.0で、他バージョンとの互換性は未確認です。"
stars: 380
forks: 33
open_issues: 5
size_kb: 1422
language: "Python"
created: "2021-03-14"
updated: "2026-02-26"
archived: false
license: "GPL-2.0"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/kenonews/status/2129367743317069850"]
fetched_at: "2026-12-07T06:36:36.819640+00:00"
---

# GameRig

## 出来ること

- Blender用のゲーム向け自動リギングアドオン。Rigifyを基盤に、変形ボーンを単一の階層にまとめ、変形ボーンのスケーリングを既定で無効にし、Bendy Bonesを使わないリグを作るとREADMEで説明されています。これらは作者による機能説明です。

## 目的・背景

- READMEは、通常のRigifyのリグをゲームエンジン向けに書き出す際の課題として、変形ボーンの階層、スケーリング、Bendy Bonesを挙げています。GameRigはこれらに対処する目的で作られています。

## 依存関係

- Blenderのアドオンとして使用し、Rigifyを有効にしてGameRigのFeature Setをインストールします。

## 実行条件

- READMEに記載された開発対象バージョンはBlender 4.5.4 LTSおよび5.0です。他のバージョンも互換性がある可能性はあるものの、追加テストが必要とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- GitHub Releasesから最新のZIPを取得します。Blenderで Edit > Preferences > Add-ons を開き、Rigifyを有効にします。次に「Install Feature Set From File...」から取得したZIPを選びます。使用時は通常のRigifyと同様に操作し、「game.」接頭辞のあるリグタイプを使います。READMEによるとv2.0では通常のリグタイプが自動でゲーム向けに変換されるため、メタリグを通常どおり作成し、「Generate Rig」ではなく「Generate GameRig」を押します。

## 変更履歴

- 2026-12-07: 初回登録
