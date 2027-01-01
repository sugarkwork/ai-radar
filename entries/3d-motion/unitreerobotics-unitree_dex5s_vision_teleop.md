---
name: "Unitree Dex5-S Vision Teleoperation"
genre: "3d-motion"
url: "https://github.com/unitreerobotics/unitree_dex5s_vision_teleop"
repo: "unitreerobotics/unitree_dex5s_vision_teleop"
license: "BSD-3-Clause"
stars: 39
language: "Python"
created: "2026-12-25"
updated: "2026-12-25"
forks: 7
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 12285
archived: false
flags: ["unverified"]
risk_notes: "READMEではLinux x86_64・Python 3.10が実行条件です。HaMeR利用時はNVIDIA GPUに加え、上流ソース、チェックポイント、MANOモデルを別途準備します。実機制御には公開リポジトリに含まれないUnitreeのクローズドソースDDSブリッジと個体別校正ファイルが必要です。投稿にあるペン回し学習および成功率86.3%は、添付READMEから確認できないため記載していません。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/masahirochaen/status/2137761866789323028"]
fetched_at: "2027-01-01T08:37:20.192597+00:00"
---

# Unitree Dex5-S Vision Teleoperation

## 出来ること

- USBカメラ映像から素手を追跡し、Unitree Dex5-Sの手指動作へリターゲットします。ライブカメラと3Dシミュレーション、録画動画の推論・シミュレーション再生に対応し、別途DDSブリッジを用意すれば実機制御も構成できます。MediaPipeはCPUで動作し、HaMeRは3Dキーポイント再構成にNVIDIA GPUを推奨します。

## 目的・背景

- Dex5-S向けの単眼ビジョン遠隔操作を提供するリポジトリです。Webコンソールで人の手の3D骨格とDex5-Sシミュレーションを並べて確認でき、カメラや操作者を変更した際の対話式校正にも対応します。

## 依存関係

- README記載の導入手順はthird_party/unitree_sdk2_pythonサブモジュール、Python依存関係（requirements.txtおよびrequirements-chumpy.txt）を使用します。HaMeRバックエンドには上流HaMeRソース、チェックポイント、MANOモデルを別途準備します。物理ハードウェア制御には別配布のUnitree DDSブリッジが必要です。

## 実行条件

- Linux x86_64、Python 3.10。ライブモードは720p以上・30Hz以上を推奨する標準USBカメラに対応します。MediaPipeバックエンドはCPUで実行可能。HaMeRはCUDA対応NVIDIA GPUを推奨します。実機制御にはDex5-Sと別途DDSブリッジが必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリを取得して`third_party/unitree_sdk2_python`サブモジュールを初期化し、Python 3.10仮想環境で`requirements.txt`と`requirements-chumpy.txt`を導入します。CPUなら`./check.sh --mode live --no-hardware --backend mediapipe`、続けて`./start.sh --mode live --no-hardware --backend mediapipe`を実行します。HaMeRを使う場合はREADMEのHaMeRセットアップガイドに従って必要素材を準備し、`--backend hamer`を指定します。

## 変更履歴

- 2027-01-01: 初回登録
