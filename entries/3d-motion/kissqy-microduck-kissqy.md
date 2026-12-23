---
name: "Microduck-kissqy"
genre: "3d-motion"
url: "https://github.com/kissqy/Microduck-kissqy"
repo: "kissqy/Microduck-kissqy"
license: "unknown"
flags: ["unverified"]
risk_notes: "組み立て、書き込み、校正、歩行などの手順と機能はREADMEに記載された作者の説明で、実用性・再現性は未確認。部品・予算・互換性などの詳細はリンク先の案内を参照。 GitHub APIでライセンスを確認できていません。"
stars: 673
forks: 120
open_issues: 18
size_kb: 495305
language: "Rust"
created: "2026-10-07"
updated: "2026-12-22"
archived: false
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/hsianghui/status/2135545796678545743"]
fetched_at: "2026-12-23T03:08:45.985380+00:00"
---

# Microduck-kissqy

## 出来ること

- 作者のREADMEによると、Pollen Robotics Microduck 0.15.1をベースに、飛特 HD1910サーボ15個とRadxa ZERO 3Wを使う二足歩行ロボットの複製を案内する。システムイメージ、中国語のロボット制御画面、既成ONNX動作モデル、HAT・独立IMU・HUBの基板、STL／3MF印刷データを掲載。中文AI音声、カメラ映像と動作呼び出し、強化学習用の制御画面も説明されている。

## 目的・背景

- READMEは「从零做一只会走的机器人鸭」を掲げ、部品購入から組み立て、起動、任意の動作訓練までの複製手順を案内する。作者は通常の複製では自分でモデルを訓練する必要はなく、付属の既成モデルを使えると説明している。

## 依存関係

- 作者の説明では、構成要素としてRadxa ZERO 3W、飛特 HD1910サーボ15個、対応するHAT／IMU／HUBを挙げている。詳しい部品・購入条件はREADME内の采购清单へのリンクを参照。

## 実行条件

- 作者の案内する通常の流れは、部品をそろえ、組み立て・配線を行い、システムを書き込み、ネットワークを設定して本体を校正し、付属の既成モデルで歩行を試す順。追加の動作訓練は任意。個別のOS要件や全環境の互換性はこのREADME抜粋からは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの「从零复刻」案内に沿って、①采购清单で部品をそろえる、②装配・接线案内で組み立てと配線を行う、③システムを書き込み、ネットワーク設定と校正をして既成モデルで歩行を試す。新しい動作の訓練は必要な場合にのみ追加で行う。

## 変更履歴

- 2026-12-23: 初回登録
