---
name: "ComfyUI-Stagehand"
genre: "image-gen"
url: "https://github.com/Asaghon/ComfyUI-Stagehand"
repo: "Asaghon/ComfyUI-Stagehand"
stars: 32
forks: 4
open_issues: 1
size_kb: 1477
language: "Python"
created: "2026-12-20"
updated: "2026-12-21"
archived: false
license: "MIT"
commits_30d: 10
commits_90d: 10
commit_cadence: "weekly"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135405003586298089"]
fetched_at: "2026-12-23T04:47:17.327416+00:00"
---

# ComfyUI-Stagehand

## 出来ること

- ComfyUI用ノード。キャンバス上で人物ごとに領域を描き、シーン全体の説明と領域ごとの説明・LoRAを設定する。自動セグメンテーションを追加すると、生成途中で人物を検出して身体形状のマスクを作る。無効時は描いたボックスがマスクになる。READMEではMOSS-Image向けとして開発され、Krea 2向けの適応版もあると説明されている。

## 目的・背景

- READMEによると、通常のキャラクターLoRAは画像全体に影響し、複数のLoRAが混ざることがある。Stagehandは領域に説明を割り当て、その範囲内でLoRAを使う構成を提供する。READMEは、Krea 2はボックスを読み取れないため、特に人物同士が接触する場合に結果が悪くなる可能性を記している。

## 依存関係

- ComfyUIと、モデル・テキストエンコーダー・VAEが必要。README記載の組み合わせは、MOSS-Image＋Qwen3.5 9B、またはKrea 2 Turbo/Raw＋Qwen3-VL 4B。自動セグメンテーションにはUltralyticsパッケージとperson_yolov8m-seg.ptが必要。任意のSAM 3.1利用時は指定チェックポイントと最近のComfyUIが必要で、Ultralyticsパッケージは不要とされる。

## 実行条件

- READMEにはWindowsポータブル版ComfyUIでのUltralytics導入コマンドと、その他の環境でComfyUIのPython環境を有効にしてpip installする手順がある。バージョン要件や対応OSの網羅的な記載は確認できない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをZIPで取得して展開し、ファイルが直接入るようにフォルダーをComfyUI/custom_nodesへ配置する（または同ディレクトリでREADME記載のgit cloneコマンドを実行）。2. 自動セグメンテーションを使う場合はperson_yolov8m-seg.ptをComfyUI/models/ultralytics/segmへ置き、Ultralyticsを導入する。3. ComfyUIを再起動してブラウザーを更新する。4. 対応モデル類をローダーに設定し、キャンバスのmodel/clip出力などをKSamplerへ接続する。sceneに画像全体を記述し、キャンバス上でボックスを描いて人物説明を入力し、必要ならAdd LoRAでLoRAを設定して実行する。

## 変更履歴

- 2026-12-23: 初回登録
