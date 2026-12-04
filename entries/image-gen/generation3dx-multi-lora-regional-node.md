---
name: "Multi LoRA Regional Node"
genre: "image-gen"
url: "https://github.com/Generation3dX/Multi-LoRA-Regional-Node"
repo: "Generation3dX/Multi-LoRA-Regional-Node"
license: "MIT"
stars: 3
language: "Python"
created: "2026-11-12"
updated: "2026-11-29"
forks: 1
open_issues: 0
commits_30d: 14
commit_cadence: "weekly"
commits_90d: 14
size_kb: 3258
archived: false
flags: []
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
risk_notes: ""
sources: ["https://x.com/higana_yogana/status/2127444027725512937"]
fetched_at: "2026-12-01T01:34:52.482744+00:00"
---

# Multi LoRA Regional Node

## 出来ること

- ComfyUIでMOSS-ImageまたはKrea 2を使う際、複数のキャラクターLoRAをそれぞれのバウンディングボックス内に適用する。READMEによると、各LoRAの寄与を実行時に加え、ボックスから作ったマスクで制限し、モデル重みはパッチしない。Krea 2では位置指定は左・中央・右などの粗い表現となる。

## 目的・背景

- キャラクターごとのレイアウト指定とLoRAの適用範囲に同じボックス情報を使い、両者がずれないようにする。READMEでは、共有プロンプトへのLoRA適用はキャラクター間でトークンを共有するため既定でオフとし、Phase 2では効果がなかったと説明している（作者の報告）。

## 依存関係

- READMEでは追加依存関係なしとされている。ComfyUI本体に加え、MOSS-ImageとKrea 2のネイティブ対応が必要。

## 実行条件

- ComfyUI 0.42以上が必要。解像度セレクター連携では、幅・高さを同じResolution Selectorに接続するか、両方を未接続にする。別のノードに接続した場合は実行が拒否されるとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをComfyUI/custom_nodes/にクローンしてComfyUIを再起動する。Create Bounding Boxesでキャラクターごとの箱と説明を作り、Regional Layout Encodeにclip・elements・画像サイズ・全体プロンプトを接続する。キャラクターごとにRegional LoRA Loaderを追加し、箱番号・LoRA・strengthを指定する。Apply Regional LoRAsにmodel、同じelements、各Loaderを接続し、出力MODELをサンプラーに接続する。

## 変更履歴

- 2026-12-04: 初回登録
