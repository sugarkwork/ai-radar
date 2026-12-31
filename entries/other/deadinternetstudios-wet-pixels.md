---
name: "Wet Pixels"
genre: "other"
url: "https://github.com/DeadInternetStudios/wet-pixels"
repo: "DeadInternetStudios/wet-pixels"
license: "MIT"
stars: 2403
language: "Python"
created: "2026-12-30"
updated: "2026-12-30"
forks: 200
open_issues: 0
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 2
size_kb: 30953
archived: false
flags: ["unverified"]
risk_notes: "READMEではAI skillによる利用を案内しているが、対応するエージェントや推奨モデルの動作・効果は独立確認していない。リアルタイム照明・天候レンダラーはREADMEの説明上Godot 4.8 stableを使用する。"
type: "repo"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/OLDPANN/status/2138457205108342889"]
fetched_at: "2026-12-31T04:17:21.420358+00:00"
---

# Wet Pixels

## 出来ること

- Python CLIで画像やZIP/Aseprite由来の素材を読み込み、ピクセルアートの確認、レイヤー編集、アニメーション情報の扱い、スプライトシートとフレーム情報のエクスポートができるとREADMEに記載されています。Godotではリアルタイム照明・天候・時刻表現を扱うレンダラーが案内されています。

## 目的・背景

- READMEでは、パレットやピクセルサイズの不統一、アニメーション時の足滑り、固定的な照明や影、屋根を通り抜ける雨など、ピクセルアートゲーム制作上の課題への対処を目指すと説明しています。これは作者の説明です。

## 依存関係

- READMEの最短手順ではPython 3.10以上とPillow 10以上を要求しています。リアルタイム照明・天候レンダラーにはGodot 4.8 stableを使用すると記載されています。

## 実行条件

- README記載のmacOS/Linux向け基本手順は、Python仮想環境を作成し、ソースフォルダーで`python -m pip install .`を実行して`pixel doctor`を起動するものです。WindowsとZIPでの導入手順は`docs/install.md`を参照するよう案内されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README掲載の例では、仮想環境を作成して有効化し、`python -m pip install .`、`pixel doctor`を実行します。その後、`pixel import skills/pixel/scripts/wet_pixels/screen/ghost.png --clip ghost -o build/ghost`で素材を読み込み、`pixel proof build/ghost --scale 3 -o build/proof.png`で確認画像を作り、`pixel export build/ghost --no-godot -o build/sheets`でエクスポートします。READMEによると出力にはピクセル画像とフレーム位置・長さ等を記録するJSONが含まれます。

## 変更履歴

- 2026-12-31: 初回登録
