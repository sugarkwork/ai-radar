---
name: "Miyura"
genre: "3d-motion"
url: "https://github.com/amamegurine/Miyura"
repo: "amamegurine/Miyura"
license: "unknown"
stars: 1
language: "C++"
created: "2026-12-12"
updated: "2026-12-27"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 11474
archived: false
flags: ["unverified"]
risk_notes: "開発中で、API・ファイル形式・結果がバージョン間で変わる可能性がある。大きな動きでは貫通が起きる場合があるとREADMEに記載。Blenderのパネルは中国語のみ。ライセンスは確認できない。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/BeyondTheBoxCN/status/2137322647906341268"]
fetched_at: "2026-12-28T04:56:11.875899+00:00"
---

# Miyura

## 出来ること

- 髪、スカート、リボン、マント、アクセサリー向けの物理ソルバー。Blenderではモデルとアニメーションを読み込み、骨格を解析してプレビューし、シミュレーション結果をキーフレームにベイクできる。READMEにはUnreal Engine 5用プラグインも記載されている。

## 目的・背景

- 特定のソフトに依存しないCライブラリとして提供され、BlenderとUnreal Engine 5向けプラグインを同梱。READMEでは、髪やスカート等の設定・シミュレーションを行う用途として説明されている。

## 依存関係

- README記載の要件はWindows x64。Blender版はBlender 4.5以降（4.5.5、5.3.1でテスト）。Unreal Engine版は5.8（5.8.3、5.8.4でテスト）で、プラグインを自分でビルドする必要がある。ビルドにはVisual Studio 2022のC++デスクトップワークロード、CMake 3.20以降、Python 3が必要。

## 実行条件

- Blenderでは配布リリースのWindows x64 ZIPを取得し、Preferences > Get Extensions > Install from Diskから導入する。モデルとアニメーションを読み込み、アーマチュアを選択してMiyuraパネルから解析、プレビュー、調整、ベイクを行う。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. モデルとアニメーションを読み込み、アーマチュアを選択する。
2. 3DビューでNキーを押し、Miyuraタブを開いて「分析骨架」を実行する。
3. 「实时预览」でタイムラインを再生し、必要に応じて物理の感触を調整する。
4. 「烘焙动画」でシーンのフレーム範囲に結果をキーフレームとして書き出す。

READMEでは、髪・スカートのボーン自体にはキーフレームを設定せず、頭や腰などの体側をアニメーションすること、非均一スケールのモデルは先に適用することを案内している。

## 変更履歴

- 2026-12-28: 初回登録
