---
name: "一点守护（Doti Kids Router）"
genre: "other"
url: "https://github.com/xautlx/doti-kids-router"
repo: "xautlx/doti-kids-router"
license: "Apache-2.0"
stars: 211
language: "ucode"
created: "2026-10-30"
updated: "2026-12-29"
forks: 19
open_issues: 1
commits_30d: 29
commit_cadence: "daily"
commits_90d: 56
size_kb: 9407
archived: false
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は「到时间自动限速」と説明していますが、READMEは固定時間帯を待たず、子どもが使い始めた時点から利用と速度制限を自動で切り替える仕様を説明しています。 投稿は「到時間」になると制限すると説明していますが、READMEでは固定時刻ではなく、子どもが使い始めた時点から「使う・速度を落とす」を自動で切り替える仕様です。対象機器・ファームウェアの実測欄は一部の組み合わせのみ確認済みで、空欄は未テストです。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/bkdgiffug/status/2138455348797202657"]
fetched_at: "2026-12-31T06:47:53.908015+00:00"
---

# 一点守护（Doti Kids Router）

## 出来ること

- OpenWrtルーター上で、子ども用ネットワークの利用時間や通信速度、ウェブサイトのブロックを管理するプラグインです。READMEでは、利用と速度制限を自動で切り替えること、子どもの端末にアプリを入れずに使えること、微信ミニプログラムから管理できることを説明しています。固定時間帯の設定、1日の上限、最大3つの子ども用Wi-Fi、臨時の利用許可、利用記録も挙げています。

## 目的・背景

- 作者は、固定時間帯だけの管理では利用開始のタイミングに合わないこと、時間になった時点で通信を切ると会話や調べものも中断されること、端末ごとの管理では複数端末の利用時間をまとめにくいことを開発背景として挙げています。これらはREADMEに記された作者の説明です。

## 依存関係

- READMEには個別の依存パッケージ一覧は記載されていません。インストール時に不足依存を補うとの説明がありますが、具体的な依存関係はここでは確定できません。

## 実行条件

- READMEの要件はOpenWrt 22.03以降（firewall4が必要）、またはImmortalWrt・Kwrt・iStoreOSなどの派生ファームウェアです。空き容量は800KB以上、CPUアーキテクチャは問わないと記載されています。READMEの実測表では、一部の機器とファームウェアの組み合わせに確認済み印があり、空欄は未テストです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 要件を確認したうえで、ルーターにSSH接続して次を実行します。

```sh
cd /tmp && wget -O install.sh https://gitee.com/xautlx/doti-kids-router/raw/main/install.sh && sh install.sh
```

その後、ルーター管理画面の「サービス → 一点守护」から表示されたコードをスマートフォンで読み取り、微信ミニプログラムに紐付ける手順です。

## 変更履歴

- 2026-12-31: 初回登録
