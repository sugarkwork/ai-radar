---
name: "tinyNeDO"
genre: "3d-motion"
url: "https://github.com/wrong-nebula/tinyNeDO"
repo: "wrong-nebula/tinyNeDO"
license: "Apache-2.0"
stars: 462
language: "JavaScript"
created: "2026-12-07"
updated: "2026-12-14"
forks: 42
open_issues: 11
commits_30d: 53
commit_cadence: "daily"
commits_90d: 53
size_kb: 6134
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された性能値、ベンチマーク、シミュレーション効果は作者の報告で、独立実測は未確認。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/cutetoxicguy/status/2130724166483783743"]
fetched_at: "2026-12-28T09:43:30.168404+00:00"
---

# tinyNeDO

## 出来ること

- READMEによると、布、弾性ロッド／髪、体積ソフトボディのシミュレーションに対応し、布の破断、剛体と変形体の双方向相互作用、GLB／OBJメッシュからのSDF生成を扱う。WebGPUの11シーンデモとThree.js向けの例を掲載している。README記載の機能・性能は作者の説明であり、独立検証は未確認。

## 目的・背景

- NeDO（Neural Deformable Optimizer）を基にしたTiny-NeDO v3の実装として説明されている。READMEはGPU上で動作する3段階マルチグリッドV-cycle構成を掲げている。

## 依存関係

- README記載のブラウザデモは静的HTTPサーバーで配信でき、ビルド手順は不要。Three.js連携パッケージについては、READMEから個別の依存バージョンや全依存関係を確定できない。

## 実行条件

- READMEのQuick Startではリポジトリを取得し、`python3 -m http.server 8000`で配信する。WebGPUデモのブラウザ条件としてChrome 113+、Edge、Safari 18+を記載。GPUやOSごとの詳細な動作条件はREADMEの記載範囲を確認すること。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- リポジトリをcloneし、`cd tinyNeDO`の後に`python3 -m http.server 8000`を実行してローカル配信する。ブラウザでデモを開き、HUDの「Tune / Drop ▾」からSilk／Linen／Denim、風、剛性を調整できるとREADMEに記載。`.glb`／`.obj`はドラッグ＆ドロップで読み込める。自己接触ではエッジ間接触を有効にし、初期状態で面が交差していないことを確認する。READMEは、DATでは既存の交差を解消できないこと、大きなピン移動にはsubsteps増加が必要なこと、接触バッファが満杯の場合に一部頂点が次の探索まで位置を保持することも説明している。

## 変更履歴

- 2026-12-28: 初回登録
