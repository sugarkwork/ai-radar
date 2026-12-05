---
name: "openhouse"
genre: "other"
url: "https://github.com/YusufOzmen01/openhouse"
repo: "YusufOzmen01/openhouse"
license: "MIT"
stars: 294
language: "C++"
created: "2026-10-22"
updated: "2026-11-22"
forks: 28
open_issues: 1
commits_30d: 100
commit_cadence: "daily"
commits_90d: 100
size_kb: 22259
archived: false
flags: []
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
risk_notes: ""
sources: ["https://x.com/marquina_osu/status/2119455444649365971"]
fetched_at: "2026-11-22T13:29:39.980089+00:00"
---

# openhouse

> 出典の確認日時: 2026-11-22 13:28 UTC ～ 2026-11-22 13:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- READMEでは、SteamVRのLighthouseドライバーの置き換えとして動作し、SteamVRのほかMonado/WiVRn経由で利用できると説明されています。複数デバイスで共通のルーム情報を使うこと、追跡復帰、反射光や不良な光ヒットへの対処、高速移動時の追跡処理などの変更が挙げられています。Lighthouse 1.0基地局は標準では最大2台、付属のlhbsファームウェア利用時は最大4台に対応するとREADMEは述べています。比較表に記載された改善効果は配布者の説明です。

## 目的・背景

- SteamVR標準ドライバーでのルーム学習、追跡ロス、高速移動、ジッターなどの挙動を改善する目的で作られた、ドロップイン置き換えドライバーです。カスタムプログラムから利用するためのC++ APIも案内されています。作者はAI支援で開発し、自身と友人によるテストを行った一方、コードの可読性を保証できないとREADMEで説明しています。

## 依存関係

- Linuxでトラッキング可視化ツールを使う場合はglfwが必要とREADMEに記載されています。LinuxインストーラーによるMonado/WiVRnの更新確認設定は任意です。

## 実行条件

- SteamVRはWindowsとLinuxで利用可能とREADMEに記載されています。Monado/WiVRnではMonadoのsteamvr_lhドライバー経由で動作します。Lighthouse 1.0基地局を3台以上同時利用する場合はlhbsファームウェアが必要です。このファームウェアは1.0基地局専用で、2.0基地局に書き込まないようREADMEが強く注意しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 各プラットフォーム用の最新リリースを取得し、SteamVR（およびMonado/WiVRn）を終了してから導入します。Windowsはzipを展開してopenhouse-installer.exeを起動し、1を選択します。Linuxはopenhouse-driver-linux.tar.gzを展開し、ディレクトリ内で ./install.sh を実行します。標準ドライバーへ戻すにはWindowsではインストーラーで2を選択し、Linuxでは ./uninstall.sh を実行します。1.0基地局を3台以上使う場合のファームウェア導入・チャンネル設定・復元手順はREADMEを確認してください。

## 変更履歴

- 2026-12-05: 初回登録
