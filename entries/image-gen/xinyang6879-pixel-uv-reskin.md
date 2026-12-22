---
name: "Pixel UV Reskin"
genre: "image-gen"
url: "https://github.com/xinyang6879/pixel-uv-reskin"
repo: "xinyang6879/pixel-uv-reskin"
license: "unknown"
stars: 2
language: "JavaScript"
created: "2026-12-17"
updated: "2026-12-17"
forks: 0
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 304
archived: false
flags: ["unverified"]
risk_notes: "READMEにライセンスの記載がなく、API測定でもライセンスはunknown。READMEに記載された8フレーム・32×32のナイト歩行サイクルを使う例は説明されているが、実用性や再現性は独立確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2135012416215748880"]
fetched_at: "2026-12-21T20:36:30.947485+00:00"
---

# Pixel UV Reskin

## 出来ること

- 2Dピクセルアートのキャラクタースプライトシートと歩行サイクルをリスキンする。Frame 0を塗り直し、RGBAのUV座標参照シートを生成する。再塗装したFrame 0の位置合わせと隙間埋めを行い、スプライトシート、またはWebGL2、Canvas 2D、PixiJS、Phaser、Godot 4、Unity向けのシェーダーを出力する。READMEには、外側のアクセサリー追跡にA=128を使うとある。

## 目的・背景

- 既存の2Dピクセルアートアニメーションのキャラクター外見を、各フレームを個別に描き直さずに変更するためのツール。機能説明はリポジトリREADMEの記述に基づく。

## 依存関係

- Node.js 20以上。JavaScript CLIは外部npmパッケージ不要。Python CLIでGIF入出力を使う場合はnumpy、scipy、Pillowが必要。

## 実行条件

- 入力は、個々のフレームが最大256×256の2Dピクセルアートアニメーションシート。READMEでは8フレーム・32×32のナイト歩行サイクルを使う例を示している。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの例では、付属の8フレーム・32×32のナイト歩行サイクルからUV lookup sheetを作成し、Frame 0用に「crimson horned armor」「hooded forest ranger without cape」「violet arcanist」の3種類のスキンを作り、ゲーム内でのスキン切替を設定する。README抜粋には具体的なCLIコマンドや実行結果は記載されていない。

## 変更履歴

- 2026-12-22: 初回登録
