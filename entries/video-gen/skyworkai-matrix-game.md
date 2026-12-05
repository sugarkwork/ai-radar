---
name: "Matrix-Game"
genre: "video-gen"
url: "https://github.com/SkyworkAI/Matrix-Game"
repo: "SkyworkAI/Matrix-Game"
license: "MIT"
stars: 2972
language: "Python"
created: "2025-05-06"
updated: "2026-10-29"
forks: 309
open_issues: 46
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 25
size_kb: 316622
archived: false
flags: ["unverified"]
risk_notes: "README冒頭は4.0のライセンスをApache-2.0、旧版を含むリポジトリのライセンスをMITとしている。第三者コンポーネントとアセットは個別ライセンス。"
type: "repo"
added: "2026-12-05"
first_seen: "2026-12-05"
sources: ["https://x.com/heyrimsha/status/2124818450749239640"]
fetched_at: "2026-11-24T00:29:09.106499+00:00"
---

# Matrix-Game

> 出典の確認日時: 2026-11-24 00:29 UTC。確認当時の記録です。現在の状態・利用条件・数値は再確認していません。

## 出来ること

- Matrix-Game 4.0は、実行可能なゲームエンジンでゲームプレイ・物理・プレイヤー入力を処理し、因果的な動画モデルで低ポリゴンRGBフレームから詳細な映像をストリーミング生成する。READMEは3シーン（Medieval Castle、Ancient Egypt、City Racing）のモデルを案内し、A100、RTX 5090、RTX 5080、RTX 5070 Ti向けの単一GPU推論経路を記載している。RTX 5080で最大67 FPS、RTX 5070 Tiで最大58 FPSという値は、固定プロンプト使用時、864×480、定常状態、動画I/Oを除外した作者報告。

## 目的・背景

- Skywork AIによるオープンソースの対話型ワールドモデルシリーズ。4.0では実行可能なゲームエンジンと動画モデルを組み合わせ、エンジンがゲーム状態を担い、モデルが映像を描画する構成を採る。READMEから技術レポート、プロジェクトサイト、モデルとゲームアセットを案内している。

## 依存関係

- README冒頭だけでは具体的なソフトウェア依存関係は確認できない。4.0のインストール手順はMatrix-Game-4/README.mdを参照。モデル重み、ゲームアセット、推論設定ファイルはHugging Faceリポジトリで配布すると記載されている。

## 実行条件

- READMEはA100、RTX 5090、RTX 5080、RTX 5070 Ti向けの単一GPU推論経路を案内している。必要なGPUメモリやソフトウェアバージョンなどの詳細条件は、ここに添付されたREADMEでは確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリのMatrix-Game-4/README.mdにあるインストール、リソース取得、オフライン描画、ブラウザデモの案内を参照する。モデル重みとゲームアセットはREADME記載のHugging Faceリポジトリから取得する。

## 変更履歴

- 2026-12-05: 初回登録
