---
name: "dashsplat"
genre: "3d-motion"
url: "https://github.com/R44VC0RP/dashsplat"
repo: "R44VC0RP/dashsplat"
license: "Apache-2.0"
stars: 480
language: "Python"
created: "2026-11-22"
updated: "2026-11-22"
forks: 81
open_issues: 6
commits_30d: 0
commit_cadence: "stale"
commits_90d: 1
size_kb: 240349
archived: false
flags: ["unverified"]
risk_notes: "READMEによると実行例は著者のHW4搭載Model 3による1回の走行のみで、他車種・HW3・夜間・雨天は未検証。処理はリアルタイムではなく、生成ビューの空や看板には創作・文字崩れがあり、広い視点移動には対応しない。READMEに記載された性能値はリポジトリ内レポートに基づく著者側の報告。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/cutetoxicguy/status/2126345313267138897"]
fetched_at: "2027-01-01T20:44:51.505610+00:00"
---

# dashsplat

## 出来ること

- Teslaの6方向ダッシュカメラ映像から、カメラ校正、車両姿勢推定、道路テクスチャ生成、Gaussian splatのシーン構築、車両追跡を行い、走行をブラウザーで再生する。生成追走ビューも備える。README記載の試走では、空の創作や看板の文字崩れ、物体形状のにじみなどが報告されている。

## 目的・背景

- 実走行映像をもとに周囲の3Dシーンを再構成し、別のカメラ視点から走行を見られるようにする実験的な趣味プロジェクト。READMEではAIコーディングエージェントのチームが約1日で構築したと説明されている。Teslaとは無関係で、著者自身の車両と映像を使用。

## 依存関係

- READMEに記載された構成要素は、深度推定のDepth Anything 3とMapAnything、マスク生成のMask2Former、生成追走ビューのNVIDIA Difix-ref、ブラウザー表示のthree.jsとSpark。

## 実行条件

- Teslaが映像に埋め込むSEIメタデータを利用し、READMEではファームウェア2025.44.25以降の映像を条件としている。2026.20以降は多くの市場でクリップが既定で暗号化されるため、車内またはdashcam.tesla.comで復号が必要と説明。調整対象はHW4搭載Model 3の1台で、他車種や夜間・雨天は未検証。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADMEの範囲に、利用者向けの具体的な実行コマンドや最短セットアップ手順は確認できない。READMEは、取り込み、校正、姿勢推定、道路・深度・マスク処理、シーン生成、ビューアーという処理段階を説明している。

## 変更履歴

- 2027-01-01: 初回登録
