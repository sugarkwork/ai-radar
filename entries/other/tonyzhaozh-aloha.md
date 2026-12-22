---
name: "ALOHA"
genre: "other"
url: "https://github.com/tonyzhaozh/aloha"
flags: ["unverified"]
risk_notes: "模倣学習の訓練には別途ACTの導入が必要。READMEで動作確認済みとされる環境はUbuntu 18.04/20.04とROS 1 Noetic。ROS 2は検証中と記載。"
repo: "tonyzhaozh/aloha"
stars: 2383
forks: 340
open_issues: 26
size_kb: 43705
language: "Python"
created: "2023-02-22"
updated: "2024-04-19"
archived: false
license: "MIT"
commits_30d: 0
commits_90d: 0
commit_cadence: "stale"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AKhomssi/status/2134939431257907383"]
fetched_at: "2026-12-21T13:28:06.605333+00:00"
---

# ALOHA

## 出来ること

- ALOHAハードウェアを使った双腕遠隔操作、エピソードのHDF5保存、可視化、実機での再生を提供する。

## 目的・背景

- 操作者が左右のマスターアームを動かし、対応するロボットアームを操作して模倣学習用のデータを収集する。訓練には別リポジトリのACTを使用する。

## 依存関係

- ROS Noetic、Interbotixソフトウェア、usb-cam、cv-bridge、Conda環境のPython 3.8.10。Pythonパッケージにはtorch、torchvision、pyquaternion、pyyaml、rospkg、pexpect、mujoco 2.3.7、dm_control 1.0.14、opencv-python、matplotlib、einops、packaging、h5pyを指定。

## 実行条件

- READMEは4台のロボットと4台のカメラを構成し、最低6個のUSB 3ポートを推奨。ロボット接続にはUSBハブや延長ケーブルを使わず、カメラはハブ1台につき最大2台とする。実機起動前に全アームをスリープ位置に置き、マスターのグリッパーを開くよう指定。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEに従いハードウェアを組み立て、ROSとInterbotixを導入する。リポジトリを~/interbotix_ws/srcに配置し、依存パッケージを導入してcatkin_makeを実行する。udevでアームとカメラの固定名を設定し、README指定のモーター設定を行う。Conda環境を構築し、ROS環境を読み込んでroslaunch aloha 4arms_teleop.launchを起動する。aloha_scriptsでpython3 one_side_teleop.py rightとleftを別端末から実行する。収集にはpython3 record_episodes.py --dataset_dir <保存先> --episode_idx 0を使用する。

## 変更履歴

- 2026-12-22: 初回登録
