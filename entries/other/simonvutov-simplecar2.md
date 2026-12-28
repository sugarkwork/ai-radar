---
name: "SimpleCar2"
genre: "other"
url: "https://github.com/SimonVutov/SimpleCar2"
repo: "SimonVutov/SimpleCar2"
license: "unknown"
stars: 54
language: "C#"
created: "2025-01-31"
updated: "2026-10-03"
forks: 10
open_issues: 0
commits_30d: 0
commit_cadence: "stale"
commits_90d: 2
size_kb: 1104822
archived: false
flags: ["unverified"]
risk_notes: "車両パラメータはデモ向けに調整され、実車計測値による較正はされていません。READMEはリポジトリ全体へのライセンス付与を示しておらず、取り込まれた車両モデル・コース・音声には個別の利用条件があります。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2130497411416285487"]
fetched_at: "2026-12-28T19:50:33.058933+00:00"
---

# SimpleCar2

## 出来ること

- UnityのRigidbodiesに適用する車両物理シミュレーションを提供します。READMEによると、サスペンション、タイヤ力、車輪回転、駆動系をC#で計算し、UnityのWheelColliderは使用しません。レイキャスト式サスペンション、縦・横方向のタイヤ力、トラクション制限、制動、転がり抵抗、RPMに応じたエンジン出力、自動・手動変速、ステアリング補助、トラクション補助などを説明しています。車輪の滑りやRPMのテレメトリ、追従・フリーカメラ、Road・Offroad・F1のデモシーンも含まれます。

## 目的・背景

- Unity上で車両物理の挙動を試し、車両パラメータを調整するための対話型プロジェクトです。READMEでは、車両パラメータはデモ向けであり、実車の計測値には較正されていないとしています。

## 依存関係

- Unity 2022.3.29f1を使用します。初回起動時にアセットのインポートとパッケージ復元が必要です。運転操作はInput Systemを使用し、カメラ・リセット・シフトのショートカットはlegacy input APIを使うため、Active Input HandlingはBothにします。

## 実行条件

- Unity HubからUnity 2022.3.29f1をインストールしてライセンスを有効化し、リポジトリを取得してUnity Hubでプロジェクトとして開きます。`Assets/Scenes/RoadF1.unity`を開いてPlayを押すとF1デモを試せます。RoadとOffroadのシーンもあります。リポジトリのアセットは約1.1 GBです。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Unity HubでUnity 2022.3.29f1をインストールし、Unityライセンスを有効化します。
2. `git clone --depth 1 https://github.com/SimonVutov/SimpleCar2.git`で取得します。
3. Unity HubでAdd project from diskを選び、取得したSimpleCar2を指定して開きます。アセットのインポートとパッケージ復元が終わるまで待ちます。
4. `Assets/Scenes/RoadF1.unity`を開いてPlayを押します。
5. Inspectorで車両の`Car`コンポーネントを選ぶと、車輪配置、半径、質量、サスペンション、トルク、グリップ、ギア比、補助機能を調整できます。

## 変更履歴

- 2026-12-28: 初回登録
