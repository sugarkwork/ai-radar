---
name: "Droidmony"
genre: "other"
url: "https://github.com/NarYuki/Droidmony"
repo: "NarYuki/Droidmony"
license: "AGPL-3.0"
stars: 3010
language: "Kotlin"
created: "2026-12-28"
updated: "2026-12-31"
forks: 280
open_issues: 92
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 3615
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/RoundtableSpace/status/2138466422028141001"]
fetched_at: "2026-12-31T10:36:50.826601+00:00"
---

# Droidmony

## 出来ること

- Android端末上でHuaweiのHarmonyOS 7を動かすアプリです。スマートフォン版とデスクトップ版のコンテナを作成でき、各コンテナはアプリとデータを分けて保持します。GPU描画、音声、カメラ、センサー、位置情報などを利用でき、.hapアプリは未署名のものも端末上で署名してインストールできます。

## 目的・背景

- HarmonyOSのプロセスをAndroidアプリ内の通常のLinuxプロセスとして実行し、Androidカーネルにない機能やアプリに許されないシステムコールをDroidmonyのランタイムで処理する構成です。READMEは開発中で粗い部分があると説明しています。

## 依存関係

- HarmonyOSファームウェアはHuaweiのサーバーから取得するか、手元の更新パッケージを使用します。GPU描画にはAdreno向けMesa TurnipまたはMali向けPanVKを使うとREADMEに記載されています。

## 実行条件

- Android 12以上、Linux 4.19以上が必要です。コンテナ作成にはスマートフォン版で13 GB、デスクトップ版で22 GBの空き容量が必要です。Snapdragon端末がサポート対象で、MaliとImmortalis GPUは試験中です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. GitHub ReleasesからAPKを取得してインストールするか、README記載の手順で自分でビルドします。
2. 初期設定でバッテリーとプロセス数の制限を解除します。
3. コンテナを作成し、ファームウェアをダウンロードするか既存の更新パッケージを指定します。
4. コンテナを起動してセットアップガイドに従います。

## 変更履歴

- 2026-12-31: 初回登録
