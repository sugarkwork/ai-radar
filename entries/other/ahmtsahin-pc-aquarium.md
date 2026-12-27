---
name: "PC Aquarium"
genre: "other"
url: "https://github.com/ahmtsahin/pc-aquarium"
repo: "ahmtsahin/pc-aquarium"
stars: 212
forks: 15
open_issues: 4
size_kb: 68239
language: "Rust"
created: "2026-12-09"
updated: "2026-12-24"
archived: false
license: "MIT"
commits_30d: 37
commits_90d: 37
commit_cadence: "daily"
flags: ["unverified"]
risk_notes: "一次資料で未確認: 技術背景・有効性・依存関係・実行条件。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/dextune/status/2131229990327058764"]
fetched_at: "2026-12-27T20:54:08.410165+00:00"
---

# PC Aquarium

## 出来ること

- READMEによると、実行中のプログラムを魚として表示し、メモリ使用量を魚の大きさ、CPU負荷を泳ぐ速さ、ネットワーク接続を泡で表現します。プログラムを開くと魚が現れ、閉じると退場し、同じプログラムに属するプロセスは一匹にまとめると説明されています。魚にカーソルを合わせるとメモリ、CPU、接続先の国などを表示。デスクトップ壁紙、ウィンドウ、全画面、スクリーンセーバーとして使えるとのことです。これらはREADMEの説明で、独立した動作確認結果ではありません。

## 目的・背景

- PCの状態を水槽の見た目に対応させ、プログラムやシステム負荷を視覚的に把握できるようにするアプリです。READMEは、CPU負荷を水流、メモリ圧迫を水の濁り、GPUをクラゲで表すと説明しています。

## 依存関係

- READMEのバッジにはRust製、wgpuレンダラー（Vulkan / DX12 / Metal）と記載されています。個別の依存ライブラリ一覧は、提示されたREADME本文では確認できません。

## 実行条件

- READMEはWindows 10/11、macOS、Linuxを対応プラットフォームとして挙げています。GPU表示はWindowsとLinuxのNVIDIAまたはAMDカードで利用でき、macOSおよびLinuxのIntelグラフィックスは未対応と説明されています。Linuxでは一部デスクトップ環境ごとの扱いが異なるとの記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 提示されたREADME本文には通常起動用ファイルの取得・起動手順が含まれていません。スクリーンセーバーとして使う場合は、入手したファイルを `pc-aquarium.scr` にコピーして右クリックし、Installを選ぶ手順が記載されています。

## 変更履歴

- 2026-12-27: 初回登録
