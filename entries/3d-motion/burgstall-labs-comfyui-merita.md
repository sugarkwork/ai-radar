---
name: "ComfyUI-MeRiTA"
genre: "3d-motion"
url: "https://github.com/Burgstall-labs/ComfyUI-MeRiTA"
flags: ["unverified"]
risk_notes: "確認結果（公式READMEとの相違）: 投稿は生成時VRAM 27GBと記載。READMEではGenerateとFullのピークが27GBとされ、Animateは12GBと明記されている。 GenerateとFullはテクスチャ生成に非商用ライセンスのFLUX.2 Klein base 9Bを使用する。上流モデルにも個別の利用条件がある。Linux以外は作者未検証。"
repo: "Burgstall-labs/ComfyUI-MeRiTA"
stars: 53
forks: 9
open_issues: 0
size_kb: 208
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
archived: false
license: "AGPL-3.0"
commits_30d: 21
commits_90d: 21
commit_cadence: "daily"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/mapte_fireball/status/2134848548563022313"]
fetched_at: "2026-12-21T11:44:17.556447+00:00"
---

# ComfyUI-MeRiTA

## 出来ること

- 4方向のキャラクターシートからテクスチャ付きのリグ済み3Dモデルを生成する。動作動画を使って骨格にアニメーションを転写し、GLBに出力する。作者によると約70万三角面、221関節、4096pxテクスチャに対応する。表情アニメーションと衣服の物理演算には未対応。足の接地補正や腕と胴体の干渉軽減を行うが、脇付近の重なりや布の伸びは残る場合がある。

## 目的・背景

- Pixal3D、Hi3D、UltraTex、SAM 3D Bodyを13のComfyUIノードで接続し、スケールとポーズを調整してリギングと補正を行う。生成済みキャラクターは再利用でき、Animateでは生成モデルを再実行しない。

## 依存関係

- ComfyUIのPixal3D、SAM3D Body、Remesh Mesh、Unwrap Meshノードが必要。追加ノードとしてComfyUI-SAM3D-BodyModを使用し、GenerateとFullではComfyui-Hi3d-T8とComfyUI-UltraTexも使用する。まぶた補正にはMediaPipeを任意で導入できる。モデルは手動で配置する。

## 実行条件

- 作者のテスト環境はLinux、Python 3.12、PyTorch 2.9.1、CUDA 13.0、RTX 5090 32GB。GenerateとFullには同一マシンのXディスプレイとOpenGL 3.3が必要。作者報告ではGenerateとFullはVRAM最大27GB、RAM約50GB、AnimateはVRAM最大12GB、RAM 17GB。torch、torchvision、torchaudioのリリースを揃える。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. ComfyUIを更新し、パッケージをcustom_nodes/ComfyUI-MeRiTAに配置する。2. ComfyUIのPythonで `pip install -r custom_nodes/ComfyUI-MeRiTA/requirements.txt` を実行する。README記載の追加ノードを指定コミットで導入し、DEPENDENCIES.mdに従ってモデルを配置する。3. ComfyUIを再起動し、example_workflows/を開く。4. 正面・右側面・背面・左側面の全身像を同じポーズで並べた画像を用意する。各像は高さ800px以上で、腕を約55度開き、指を離す。5. 全身と足が映る単一カットの動画を用意し、03_MeRiTA_Fullを実行する。再利用時は01_MeRiTA_Generateと02_MeRiTA_Animateを分けて使える。

## 変更履歴

- 2026-12-22: 初回登録
