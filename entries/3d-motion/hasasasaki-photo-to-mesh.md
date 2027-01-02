---
name: "photo-to-mesh"
genre: "3d-motion"
url: "https://github.com/Hasasasaki/photo-to-mesh"
repo: "Hasasasaki/photo-to-mesh"
license: "MIT"
stars: 19
language: "Python"
created: "2026-06-09"
updated: "2026-12-30"
forks: 4
open_issues: 2
commits_30d: 0
commit_cadence: "stale"
commits_90d: 0
size_kb: 2953
archived: false
flags: ["unverified"]
risk_notes: "作者のREADME記載に基づく機能・動作条件であり、独立した実機検証は未実施。README本文の後半は入力に含まれていないため、そこに記載された未確認事項は含めていない。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139043991379198047"]
fetched_at: "2027-01-02T08:23:22.828292+00:00"
---

# photo-to-mesh

## 出来ること

- 写真1枚からHunyuan3D-2.1、1〜4枚の指定ビューからHunyuan3D-2mvを使って3Dメッシュを生成する。対象物の既知寸法を入力して実寸スケールを設定でき、GUIからGLB（メートル）、STL（ミリメートル）、OBJ（指定単位）を出力できる。背景除去はSAM 3のテキスト指定またはrembgを選べる。

## 目的・背景

- 写真に写っていない面は生成モデルの学習済み事前分布に基づいて補われるため、READMEは本方式をフォトグラメトリではなく生成型3Dモデルと説明している。画像自体には絶対寸法がないので、入力した既知寸法に基づいてスケールを課す。

## 依存関係

- READMEのQuickstartはuv、CUDA版PyTorch、プロジェクト依存関係の導入を案内している。生成モデルの重みは初回に取得し、SAM 3を使う場合はHugging Faceでゲートされた重みへのアクセスが必要。rembgはアカウントなしで使えると記載。

## 実行条件

- README記載の条件はLinux、Python 3.10〜3.12、NVIDIA GPUとCUDA。作者はRTX 5090（32 GB）で検証したとし、形状のみのVRAM目安を約12 GBとしているが、他カードでの検証範囲やテクスチャ段階の必要量は未確定。形状重みは約8 GB、マルチビュー追加分は初回約5 GBと記載。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuickstartに従い、リポジトリをcloneして `./setup.sh core`、`./setup.sh routeC`、`./run_gui.sh` を実行する。ブラウザーGUIで写真を入力してGenerate meshを選び、必要なら実寸と単位を設定して出力する。

## 変更履歴

- 2027-01-02: 初回登録
