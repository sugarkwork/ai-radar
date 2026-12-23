---
name: "Terrace Lab"
genre: "other"
url: "https://github.com/XiaoQiGe7/godot-lowpoly-terrain"
flags: ["unverified"]
risk_notes: "unverified。実機での動作・実用性・再現性は未確認。実行条件と機能はREADMEに基づく。"
repo: "XiaoQiGe7/godot-lowpoly-terrain"
stars: 49
forks: 8
open_issues: 0
size_kb: 1155
language: "GDScript"
created: "2026-12-17"
updated: "2026-12-19"
archived: false
license: "MIT"
commits_30d: 3
commits_90d: 3
commit_cadence: "monthly"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2133955455873392927"]
fetched_at: "2026-12-23T10:11:16.872651+00:00"
---

# Terrace Lab

## 出来ること

- シードから地形・植生・水路を生成し、プレビューできる。13地形タイプ、35レイアウト、12の植生選択肢を備えるとREADMEは説明する。実行時の地形ブラシで高さを編集し、実際の高さグリッドと水面データを含む `.lpmap` を保存できる。橋や道、キャンプは適地がある場合に配置する。キャラクター移動やリアルタイム流体シミュレーションは提供しない。

## 目的・背景

- 外部アート素材を用いず、GDScriptで実行時にメッシュを生成する独立したGodotプロジェクト。地形を維持して森林だけを再生成したり、標高や水位に応じた植生を選んだりする用途を想定している。

## 依存関係

- Godot 4.7.1を使用する手順が記載されている。READMEでは外部アート素材、プラグイン、.NET環境は不要としている。

## 実行条件

- GL Compatibilityレンダラーを使用。実行時UIは簡体字中国語。ヘッドレス検査にはPATH上の `godot` コマンドが必要。手動編集の履歴はセッション内の最大64ストロークで、マップには保存されない。ブラシ編集では既存の水系を維持し、流出や侵食を再計算しない。MITライセンスとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Godot 4.7.1で `project.godot` をインポートし、F5で起動する。
2. 基础で地形を混合地貌、生态を自然分区、地形种子を1743に設定し、生成を押す。
3. 地貌で渡口を木桥、土路与营地に設定して再生成する。只换森林で地形と水路を維持して森林を変更する。
4. 高さを編集する場合はBでブラシを有効化し、1〜4でブラシを選択する。Ctrl+Sで `.lpmap` を保存する。

## 変更履歴

- 2026-12-23: 初回登録
