---
name: "Flexora"
genre: "3d-motion"
url: "https://github.com/recode2025/Flexora"
repo: "recode2025/Flexora"
license: "Apache-2.0"
stars: 72
language: "Python"
created: "2026-12-23"
updated: "2026-12-24"
forks: 3
open_issues: 0
commits_30d: 20
commit_cadence: "daily"
commits_90d: 20
size_kb: 208278
archived: false
flags: ["unverified"]
risk_notes: "一次資料で未確認: 実行条件。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136386474488566076"]
fetched_at: "2026-12-25T13:26:43.525433+00:00"
---

# Flexora

## 出来ること

- READMEによると、既存の衣装メッシュに固定エッジ、グリップ領域、弱点領域を設定し、1つまたは2つの操作対象をアニメーションして布を破断させます。シート状の布に加え、ニットのループやフィッシュネットのストランド単位の破断、2層を一緒にベイクする機能を説明しています。ベイク結果は別オブジェクトになり、元メッシュ、シェイプキー、アーマチュアは編集可能なままとされています。これらはREADMEに記載された機能説明で、独立した動作確認ではありません。

## 目的・背景

- READMEでは、NeDOに破断位置の指定とBlenderのショットへ結果を戻すツールを加えるものと説明しています。

## 依存関係

- ローカルの破断ツールはCUDAや別ランタイムなしでBlender内で実行できるとREADMEに記載されています。全身のNeDOベイクには別途GPU・ドライバー条件があり、Windows 10/11 x64、NVIDIA compute capability 8.0以上、CUDA 13.0以上をサポート条件として記載しています。Linuxは実験的・未テストで、外部NeDOランタイムまたはPython 3.12〜3.14が必要とされています。

## 実行条件

- README記載のアドオン要件はBlender 3.6以降です。Blender 4.2以降用と3.6・4.0・4.1用のZIPが案内されています。ベイク済み練習シーンの再生はBlender 4.5または5.2で可能と記載されています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderで対象の布メッシュを選び、3Dカーソルを開口位置に置きます。
2. Object Modeで「N → Flexora → Arch Tear & Rim Pull → Create Arch Tear」を実行します。
3. 2点で引く場合はEmptyを2つ作成して反対方向へ動かし、破断メッシュの「Left Grip」「Right Grip」に割り当てます。
4. 引く間は「Grip Engagement」を1、離すときは0にキーフレームし、「Bake Two-Dowel Tear」を実行します。単一接触では対象を動かして上縁を持ち上げ、「Bake Rim Pull」を実行します。

## 変更履歴

- 2026-12-25: 初回登録
