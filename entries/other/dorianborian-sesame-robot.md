---
name: "Sesame Robot Project"
genre: "other"
url: "https://github.com/dorianborian/sesame-robot"
repo: "dorianborian/sesame-robot"
license: "Apache-2.0"
language: "C"
created: "2025-11-21"
updated: "2026-12-16"
forks: 747
open_issues: 23
commits_30d: 2
commit_cadence: "monthly"
commits_90d: 6
size_kb: 246324
archived: false
stars: 5373
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・実行条件。"
type: "repo"
added: "2026-12-21"
first_seen: "2026-12-21"
sources: ["https://x.com/hsianghui/status/2134774587166802419"]
fetched_at: "2026-12-21T05:55:02.155847+00:00"
---

# Sesame Robot Project

## 出来ること

- READMEによると、ESP32を使う四足ロボットのCAD/STL、組立・配線ガイド、基本および拡張ファームウェアを収録。8個のサーボ（各脚2個）、128×64 OLEDの表情表示、Wi-Fi接続、JSON APIによるPython・JavaScript等からの操作を機能として挙げている。READMEではSesame Studioによるアニメーション作成や、Web UI・シリアルCLIによる制御にも触れている。これらはREADMEの説明であり、実機での動作確認を示すものではない。

## 目的・背景

- READMEは、表情と動きを重視した、メーカーやエンジニア向けのオープンソース・ロボティクスプロジェクトと説明している。

## 依存関係

- README記載の構築要件は、基本的なはんだ付けスキル、3Dプリンター、Arduino IDEの基礎知識。部品としてLolin S2 MiniまたはSesame Distro Board V3.2、180度MG90サーボ8個、電源を挙げている。電源条件は基板構成により異なり、S2 Miniでは5V/3A USB-C PDまたはバッテリーと降圧コンバーター、V3.2ではBambu Lab 14500バッテリーと記載。詳細はBOMを参照するよう案内している。

## 実行条件

- READMEの手順は、部品をそろえ、PLA向けパーツを印刷し、組立・配線ガイドに従って組み立て、Arduino IDEでファームウェアをアップロードしてWi-Fi AP設定を行う流れ。READMEではSesame Distro Board V3.0/V3.1を非機能または実験的として新規購入しないよう注意し、V3.2を現行版としている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. BOMを確認して部品を用意する。2. 印刷ガイドに従ってSTLをPLAで印刷する。3. Build GuideとWiring Guideに従って組み立て・配線する。4. ファームウェアをArduino IDEから書き込み、Wi-Fi AP設定を行う。各詳細資料はREADMEからリンクされている。

## 変更履歴

- 2026-12-21: 初回登録
