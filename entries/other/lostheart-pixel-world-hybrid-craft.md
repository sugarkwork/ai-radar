---
name: "Pixel World Hybrid Craft"
genre: "other"
url: "https://github.com/lostheart/pixel-world-hybrid-craft"
repo: "lostheart/pixel-world-hybrid-craft"
license: "unknown"
stars: 10
language: "Python"
created: "2026-12-14"
updated: "2026-12-14"
forks: 2
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 4947
archived: false
flags: ["unverified"]
risk_notes: "READMEにある16キャラクターの作例、コスト、処理時間、品質に関する説明はリポジトリ作者の記述であり、ここでは独立に再現・検証していない。ライセンスもREADMEの表示に基づく記載で、個々のファイルへの適用範囲は確認していない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/dextune/status/2134242339782803673"]
fetched_at: "2026-12-21T22:51:39.599293+00:00"
---

# Pixel World Hybrid Craft

## 出来ること

- READMEでは、2D/2.5Dゲーム向けに、3D Zバッファのマネキン、白箱プレビュー、AI生成テクスチャの抽出、HSVパレット置換、プログラム生成のピクセルVFX、ゲームエンジンでのシーン構成を組み合わせる制作パイプラインとして説明されている。Godot、Unity、Phaser向けの素材制作を掲げる。

## 目的・背景

- READMEは、AI生成と決定的なコード処理を使い分け、キャラクターや建物のスケール・配置をプレビューしてからテクスチャ制作に進む方針を説明している。白箱プレビューで座席の高さ、遮蔽、画面構図を確認する手順を掲げる。効果や作例の成果はREADME作者による説明。

## 依存関係

- README記載のCLI手順ではPython 3.10以上とuvを使用し、コマンドでPillowとNumPyを指定する。uvを使わない場合はpillowとnumpyでもよいと記載されている。

## 実行条件

- READMEは、CLIツールチェーンのローカル実行にAPIキーは不要と説明している。AIテクスチャ生成に使うNB3の利用条件や費用は、このCLI実行条件とは別であり、READMEの記述以上には確認していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の例では、リポジトリをcloneしてディレクトリへ移動し、`uv run --with pillow --with numpy python3 tools/build_mannequins.py`でマネキンを生成する。続けて`tools/extract_pixel_asset.py`で画像を抽出し、`tools/palette_swap.py`でパレット置換を行う。最後に`tools/compose_axial_court.py --mode previs --out-dir out_demo/previs`でプレビューし、`tools/compose_axial_court.py --mode final --plaque "太 极 殿" --out-dir out_demo/final`で最終シーンを出力する。README記載の手順であり、実行結果は独立に確認していない。

## 変更履歴

- 2026-12-22: 初回登録
