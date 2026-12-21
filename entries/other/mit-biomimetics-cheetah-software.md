---
name: "Cheetah-Software"
genre: "other"
url: "https://github.com/mit-biomimetics/Cheetah-Software"
repo: "mit-biomimetics/Cheetah-Software"
license: "MIT"
stars: 3354
language: "C++"
created: "2019-06-17"
updated: "2023-10-18"
forks: 1049
open_issues: 60
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 4264
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 有効性・依存関係。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/AKhomssi/status/2134592142853231055"]
fetched_at: "2026-12-21T03:15:04.378104+00:00"
---

# Cheetah-Software

## 出来ること

- READMEによると、ロボットおよびシミュレーション用ソフトウェアを含みます。commonには力学・ユーティリティ、robotにはロボットプログラム、simにはシミュレータが含まれ、simのみQtに依存します。

## 目的・背景

- Cheetah 3とMini Cheetahのロボットコードおよびシミュレーションを扱うリポジトリです。

## 依存関係

- README記載の依存関係はQt 5.10、LCM（Java拡張のコンパイルにJavaが必要）、Eigen、mesa-common-dev、freeglut3-dev、libblas-dev、liblapack-devです。Ipoptを使う場合はCMakeのIPOPT_OPTIONを有効にします。

## 実行条件

- README記載のビルド手順はCMakeとmakeを使います。Mini Cheetah向け実行ファイルを別のコンピュータでビルドする場合は`cmake -DMINI_CHEETAH_BUILD=TRUE`を指定します。ロボット本体でビルドする場合はこの指定は不要とされています。READMEに記載された依存関係以外の環境条件や対応言語は確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 通常ビルドは`mkdir build`、`cd build`、`cmake ..`、`./../scripts/make_types.sh`、`make -j4`の順です。シミュレータは`./sim/sim`で起動し、別の端末から`./user/${controller_folder}/${controller_name} ${robot_name} ${target_system}`形式で制御コードを起動します。Mini Cheetah向けには`mkdir mc-build`、`cd mc-build`、`cmake -DMINI_CHEETAH_BUILD=TRUE ..`、`make -j`でビルドし、機体へEthernet接続してSSHを確認後、`../scripts/send_to_mini_cheetah.sh`で転送、SSHログインして`./run_mc.sh`を実行します。README記載の手順であり、実機での動作確認はしていません。

## 変更履歴

- 2026-12-21: 初回登録
