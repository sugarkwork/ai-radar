---
name: "Dummy-Robot"
genre: "other"
url: "https://github.com/peng-zhihui/Dummy-Robot"
repo: "peng-zhihui/Dummy-Robot"
license: "unknown"
stars: 15940
language: "C"
created: "2021-10-07"
updated: "2024-03-14"
forks: 3226
open_issues: 124
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 80730
archived: false
flags: ["unverified"]
risk_notes: "GitHub APIではライセンスがunknownで、READMEにもライセンス条件の記載を確認できない。READMEによると原版は製作コストと難易度が高く、低コスト版は将来計画として説明されている。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2135354947847819281"]
fetched_at: "2026-12-22T23:22:12.760785+00:00"
---

# Dummy-Robot

## 出来ること

- READMEによると、6軸ロボットアームの運動学計算、関節運動の計画、CAN接続したモーターの同期制御を行うファームウェアが含まれる。順次実行、リアルタイム指令、軌跡追従の3つの指令モードが説明されている。作者は視覚抓取・パレタイジング、動作同期、3Dプリント・彫刻・描画などを用途例として挙げている。性能や用途適合性の独立計測結果は示されていない。

## 目的・背景

- 作者は、機械アームの設計・制御を学習や改造に利用できるよう、機構設計資料、制御基板設計、ファームウェア、関連ツールを公開したと説明している。README記載の原版はアルミCNC加工と高価なハーモニック減速機を用いる設計で、作者自身が製作コストと難易度が高いとしている。

## 依存関係

- READMEには、ファームウェア内の構成要素としてSTM32 HAL、ARM CMSIS、FreeRTOS、U8G2、Fibreが記載されている。ステッピングモーター駆動器、REF基板、Peak示教ペンダントなどのハードウェアも説明されている。

## 実行条件

- READMEはREFファームウェアをLiteOSからFreeRTOSへ移植したと説明し、STM32 HALとの互換性とSTM32CubeMXでの設定コード生成に言及している。DummyRobotの初期化にはモーター駆動器情報とアームのDHパラメータが必要とされる。具体的な対応ボード一覧や一式の再現に必要な部品・環境条件はREADME本文だけでは確定できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの記載では、Ctrl-Step駆動器はファームウェアを書き込んで初回起動時にエンコーダー校正を行い、校正に成功した後はボタン1で閉ループ制御に入り、CANまたはシリアル経由で指令する。指令仕様はソース内のUserApp/interface_can.cppとUserApp/interface_uart.cppを参照する。DummyRobot側では駆動器情報とDHパラメータを設定する。手順の実機再現性は未確認。

## 変更履歴

- 2026-12-22: 初回登録
