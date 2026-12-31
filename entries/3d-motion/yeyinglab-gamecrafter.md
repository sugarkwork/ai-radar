---
name: "GameCrafter"
genre: "3d-motion"
url: "https://github.com/YeyingLab/GameCrafter"
repo: "YeyingLab/GameCrafter"
license: "MIT"
stars: 14
language: "Python"
created: "2026-09-24"
updated: "2026-12-22"
forks: 1
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 8
size_kb: 781433
archived: false
flags: ["unverified"]
risk_notes: "生成サービスはアカウント固有のアクセスが必要で、READMEの記録環境はWindows、Python 3.12、Blender 5.2.1、Unreal Engine 5.8、Visual Studio 2022。ネイティブ統合の再現には別途ツール、対応モーション資産、サービスアクセスが必要。READMEは新規実行で生成物が同一になることを保証せず、プロセスと受け入れ条件の再現を説明している。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/dextune/status/2138560818388324598"]
fetched_at: "2026-12-31T12:53:40.336749+00:00"
---

# GameCrafter

## 出来ること

- テキストプロンプトと任意の参照画像から、探索と近接ボス戦が共存する編集可能なUnreal Engineプロジェクトを生成するフレームワーク。READMEは、プレイヤーとボスのメッシュ、スキニング、モーションのリターゲット、3種類のカメラ視点、RGB・深度・セマンティックID・スケルトン・構造的ホワイトボックスの同期出力を説明している。Blenderによる制作工程とUnreal Engineへの統合を含む。

## 目的・背景

- プロンプトからゲーム仕様を組み立て、環境・キャラクター制作、ゲームへの統合、視覚確認・プレイテスト・修復を依存関係に沿って調整するフレームワーク。READMEによると、新規実行で再現するのは工程と受け入れ条件であり、生成アセットの同一性ではない。

## 依存関係

- README記載の固定依存関係はrequirements.lock.txtを使う。ネイティブ統合にはBlender、Unreal Engine、Visual Studio C++ビルドツールとWindows SDK、対応GPUが必要。生成には設定済みゲートウェイ経由のモデル・サービスへのアカウント固有アクセスが必要。

## 実行条件

- README記載の対象はWindows。記録されたツールチェーンはPython 3.12、Blender 5.2.1、Unreal Engine 5.8、Visual Studio 2022とC++ビルドツール、Windows SDK、および設定されたUnreal Engine描画機能に対応するGPU。別途、ネイティブツール、互換モーション資産、認証済みサービスアクセスを用意する。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのPowerShell例では、まず `setup.ps1 -Python python` を実行して依存関係を用意する。次に `pipeline.py init` でUnreal Engine、Blender、ビルド先、プランナーモデルを設定し、必要なAPIキーをプロセス環境変数に設定する。新規生成は `pipeline.py run --run-dir runs\garden --prompt-file examples\prompts\sakura.txt --profile world_demo --source-policy fresh` の形式で実行する。例のパスやモデル名、認証情報は各自の環境に合わせる。

## 変更履歴

- 2026-12-31: 初回登録
