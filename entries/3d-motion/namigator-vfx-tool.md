---
name: "VFX Oven"
genre: "3d-motion"
url: "https://github.com/Namigator/vfx-tool"
repo: "Namigator/vfx-tool"
license: "unknown"
stars: 5
language: "TypeScript"
created: "2026-09-30"
updated: "2026-12-26"
forks: 2
open_issues: 0
commits_30d: 16
commit_cadence: "weekly"
commits_90d: 100
size_kb: 72122
archived: false
flags: ["unverified"]
risk_notes: "作者のREADMEに記載された機能・対応形式・利用条件に基づく情報で、独立した実機検証はありません。GitHub API上のライセンス表記はunknownですが、READMEは製品をproprietary, all rights reservedと記載し、制作・書き出ししたエフェクトはゲームで利用できるとしています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2027-01-02"
first_seen: "2027-01-02"
sources: ["https://x.com/cutetoxicguy/status/2139119487148589153"]
fetched_at: "2027-01-02T08:21:41.528492+00:00"
---

# VFX Oven

## 出来ること

- READMEによると、ブラウザーで53種類の既製エフェクトを選び、色・サイズ・速度などを調整して、タイムライン上で再生・スクラブ・ステップ操作できます。ノードグラフで内部構成を編集でき、決定論的な60 HzシミュレーションとThree.jsプレビューを備えると説明されています。Roblox、Unreal Engine 5、Godot 4、Unity 6向けの出力に加え、スプライトシート、透過PNG連番、GIF、MP4、`.vfxpack`を出力できます。エンジン向け出力の近似・省略事項は各パッケージの`report.md`に記載されるとのことです。

## 目的・背景

- ゲームエフェクトをブラウザーで作成・調整し、ゲームエンジンや動画編集ソフトで利用できる形式に出力するツールとしてREADMEに紹介されています。

## 依存関係

- ローカル実行にはNode.js 24以上とpnpmが必要です。README記載の起動手順は`pnpm install --frozen-lockfile --ignore-scripts`の後に`pnpm dev`です。

## 実行条件

- READMEでは、ウェブ版は無料・アカウント不要・インストール不要と記載されています。ローカル版はNode.js 24以上とpnpmを使い、ChromeまたはEdgeで開く手順です。Unity 6、Unreal Engine 5、Godot 4向けの取り込みには、それぞれREADME記載のインポーターや配置手順が必要です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ウェブ版を開き、Libraryからプリセットを選ぶかコンポーネントを追加します。Controlsでパラメーターを調整し、タイムラインで再生・スクラブ・ステップ操作します。必要に応じてコンポーネントのノードグラフを編集し、目的のエンジンまたはメディア形式へ書き出します。エンジンへの取り込みはREADMEのExporting表にある対象別手順に従います。

## 変更履歴

- 2027-01-02: 初回登録
