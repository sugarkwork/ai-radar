---
name: "Genga"
genre: "3d-motion"
url: "https://github.com/zjeref/genga"
flags: ["unverified"]
risk_notes: "GitHubの取得済みライセンス情報はApache-2.0だが、READMEはMITまたはApache-2.0の選択式と記載している。画像からの生成に使うダウンロードモデルには個別の利用条件があり、一部は非商用データを含む学習データを使用したとREADMEに記載されている。各モデルの条件は未確認。"
repo: "zjeref/genga"
stars: 1
forks: 0
open_issues: 0
size_kb: 12574
language: "Rust"
created: "2026-12-27"
updated: "2026-12-27"
archived: false
license: "Apache-2.0"
commits_30d: 5
commits_90d: 5
commit_cadence: "weekly"
type: "repo"
added: "2026-12-29"
first_seen: "2026-12-29"
sources: ["https://x.com/dextune/status/2137926362686259585"]
fetched_at: "2026-12-29T19:30:10.924426+00:00"
---

# Genga

## 出来ること

- 作者によると、1枚のキャラクター画像からテクスチャ、スケルトン、指定した動きを備える3Dモデルを生成し、GLBとGodot 4用シーンを書き出せる。側面画像やモデルの段階だけを再生成する指定もできる。UnityとUnreal向けのファイルも出力するとしているが、READMEではそれらのソフトで開いた検証は未実施と記載している。

## 目的・背景

- ローカル環境で画像やレシピからゲーム向けアセットを作るツール。READMEはバージョン0.1.0について、画像またはレシピからGodotへの経路を重点的にテストし、彫刻、アニメーション、レンダリング、映像の各画面は実験的と説明している。

## 依存関係

- 画像や文章からキャラクター・オブジェクトを生成する場合、READMEによると約20GBのモデルが必要で、ダウンロード前に確認が求められる。ソースからビルドする場合はRust、build-essential、libffi-devが必要。

## 実行条件

- Linux、またはWindowsのWSL 2で動作するとREADMEに記載されている。画像や文章からの生成にはVRAM 8GBのNVIDIA GPUが必要。既製の小物や建物、木などのモデリングにはGPUやモデルのダウンロードは不要としている。macOSとAMD GPUは未対応と記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEのLinux x86_64向けリリースを展開し、gengaディレクトリで `./genga doctor` を実行してから `./genga` で画面を開く。Assets → Newで画像を選び、Make、必要に応じてFix、Exportを実行する。CLIでは `./genga call empty asset.create '{"picture": "samurai.png", "moves": ["idle", "walk", "attack"], "path": "out/samurai"}'` と指定できる。READMEによると、出力にはGLB、Godot用のtscn、プレビュー、レポートが含まれる。

## 変更履歴

- 2026-12-29: 初回登録
