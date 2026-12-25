---
name: "PinchDrop_PSP"
genre: "3d-motion"
url: "https://github.com/UnrealXu/PinchDrop_PSP"
repo: "UnrealXu/PinchDrop_PSP"
license: "unknown"
stars: 9
language: "Kotlin"
created: "2026-12-09"
updated: "2026-12-10"
forks: 0
open_issues: 1
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 9
size_kb: 372980
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のリポジトリライセンスはunknownです。READMEは原作コードと文書についてPolyForm Noncommercial 1.0.0と記載し、第三者コンポーネントや追加写真には個別条件があるとしています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133260876912206060"]
fetched_at: "2026-12-25T18:59:09.078718+00:00"
---

# PinchDrop_PSP

## 出来ること

- PICO Space Pro向けの混合現実アプリです。スマートフォンに表示した対応写真をヘッドセットで認識し、手のピンチ操作で粒子を集め、手を開くと対応する3D Gaussian splatシーンを展開するとREADMEは説明しています。写真とモデルのペアをローカルで読み込み、写真の転送やモデル生成は行わないとしています。

## 目的・背景

- 対応するスマートフォン写真とGaussianモデルの組を、手のジェスチャーでMRシーンとして表示するプロジェクトです。READMEによると、ヘッドセットのカメラ映像を同梱の参照写真と照合し、対応モデルをローカルで読み込みます。

## 依存関係

- README記載の構築依存はJDK 17以降、Android SDK Platform 35、Build Tools 35.0.1、Android Platform Tools、Python 3とNumPy・OpenCVです。PICO Spatial SDKを使用するAndroidプロジェクトと記載されています。

## 実行条件

- README記載では、PICO Space Pro上で開発者モードとUSBデバッグを有効にし、アプリにカメラと手の追跡の権限を与えます。対応写真をスマートフォンに表示してヘッドセットから認識させます。Windows、macOS、Linux向けのビルド手順があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- PythonにNumPyとOpenCVを入れ、`Pico/`で`gradlew assembleDebug testDebugUnitTest`（Windowsは`gradlew.bat`）を実行します。生成APKを`adb install -r`でヘッドセットに入れ、アプリを起動します。最初のデモではREADME指定の`Phone/02-waterfall.jpg`をスマートフォンに表示します。独自シーンはJPEGまたはPNGと同じ視点のGaussianモデルを用意し、リポジトリルートで`Tools/add_scene.py`を実行して登録後、再ビルドします。

## 変更履歴

- 2026-12-25: 初回登録
