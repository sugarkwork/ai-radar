---
name: "Lamina"
genre: "3d-motion"
url: "https://github.com/marcelfarres/lamina"
repo: "marcelfarres/lamina"
stars: 53
forks: 13
open_issues: 2
size_kb: 313942
language: "Python"
created: "2026-09-10"
updated: "2026-12-24"
archived: false
license: "AGPL-3.0"
commits_30d: 100
commits_90d: 100
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/hsianghui/status/2133355739674730975"]
fetched_at: "2026-12-25T08:40:34.031216+00:00"
---

# Lamina

## 出来ること

- READMEによると、3Dモデルを積層、差し込み式、放射状、曲線リブ、折り曲げ、壁面レリーフ、帯状格子などの部品に変換する。薄すぎる部品、スロットで分断された部品、支持のない部品、材料寸法を超える部品をチェックする。SVG、DXF、PDF、EPSの加工用ファイルや、3Dプリンター向けの3MFプレートを出力する。3MFからG-codeを生成する処理はプリンター側のスライサーが担当する。

## 目的・背景

- 作者は、開発終了したAutodesk Slicer for Fusion 360で彫刻を制作していた経験から、必要な加工パラメーターを変更できるオープンソースの代替ツールとして開発したと説明している。READMEでは早期アルファ版と表示されている。

## 依存関係

- READMEにはPython 3.11以上のバッジとDockerイメージへのリンクがある。ブラウザー版はインストール不要と説明されている。ローカル実行時の追加パッケージやOS別の条件は添付READMEの範囲では確認できない。

## 実行条件

- READMEによると、ブラウザー版はアカウント不要で、Pythonをブラウザー内で実行し、モデルをアップロードしない。ローカル実行にも対応すると説明されている。ライセンス表示はAGPL-3.0。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. READMEの「Try it in your browser now」からブラウザー版を開く。
2. レーザー、CNCルーター、3Dプリンターなどの加工機を選択する。
3. 3Dモデルを読み込み、部品の構成方式を選ぶ。
4. チェック結果を確認し、必要に応じて提示された修正を適用する。
5. 部品を材料面に配置し、加工用ファイルまたは3MFを出力する。

## 変更履歴

- 2026-12-25: 初回登録
