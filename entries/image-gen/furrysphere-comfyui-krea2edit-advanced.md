---
name: "ComfyUI-Krea2Edit-Advanced"
genre: "image-gen"
url: "https://github.com/FurrySphere/comfyui-krea2edit-advanced"
flags: ["unverified"]
risk_notes: "READMEはComfyUIの具体的なバージョン要件を示していません。README記載の機能・効果について、独立した実機検証は確認していません。"
repo: "FurrySphere/comfyui-krea2edit-advanced"
stars: 11
forks: 0
open_issues: 0
size_kb: 7340
language: "Python"
created: "2026-11-15"
updated: "2026-11-25"
archived: false
license: "Apache-2.0"
commits_30d: 1
commits_90d: 6
commit_cadence: "monthly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/ai_hakase_/status/2122616677368017045"]
fetched_at: "2026-12-22T19:21:18.700059+00:00"
---

# ComfyUI-Krea2Edit-Advanced

## 出来ること

- READMEの説明では、Krea 2の編集を連鎖させる際に編集対象外の部分を元画像に保つsource hold、編集可能範囲を指定するedit mask、マスクの拡張・縮小や境界のぼかし、outpaintingに対応します。編集結果のlatentを次の編集のsourceに渡す手順も説明されています。これらはREADMEに記載された機能・効果です。

## 目的・背景

- READMEによると、Krea 2は各実行で画像全体をノイズから描き直すため、編集を重ねると変更を求めていない部分がずれたり暗くなったりすることがあります。このforkはsource holdとedit maskを追加し、その問題を抑えることを目的としていると説明しています。

## 依存関係

- READMEでは、元プロジェクトが必要とするものとして、ネイティブKrea 2対応のComfyUI、Krea 2モデル（RawまたはTurbo）、Qwen3-VL 4B text encoder、Krea 2 Edit LoRAのいずれかを挙げています。追加のPython依存関係はないとの記載です。モデルやLoRAの入手先・一般的な要件は元プロジェクトのREADMEを参照するよう案内されています。

## 実行条件

- ComfyUIのcustom_nodes配下にリポジトリをcloneしてComfyUIを再起動します。README付属の例を使う場合は、placeholderのモデルファイル名と入力画像example.pngを手元のファイルに置き換えます。ComfyUIの必要バージョンはREADMEに明記されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで `git clone https://github.com/FurrySphere/comfyui-krea2edit-advanced` を実行し、ComfyUIを再起動します。README記載の例では `workflows/krea2_edit_advanced_api.json` が単一編集用、`workflows/krea2_edit_advanced_chain_api.json` が6段階の編集用です。例のplaceholderモデル名と `example.png` を実際のファイルに合わせて変更します。

## 変更履歴

- 2026-12-22: 初回登録
