---
name: "AnyVFX"
genre: "coding-agent"
url: "https://github.com/gokayfem/anyvfx"
flags: ["unverified"]
risk_notes: "READMEでは実験段階とされ、実例は正方形・約12フレームの4クリップです。作者の記述では参照と完全一致せず、各例で人が比較・修正しています。ほかの形状や環境での実用性・再現性は確認されていません。"
repo: "gokayfem/anyvfx"
stars: 90
forks: 1
open_issues: 0
size_kb: 69523
language: "Python"
created: "2026-11-26"
updated: "2026-12-07"
archived: false
license: "MIT"
commits_30d: 1
commits_90d: 5
commit_cadence: "monthly"
type: "repo"
added: "2026-12-26"
first_seen: "2026-12-26"
sources: ["https://x.com/cutetoxicguy/status/2132777695855718470"]
fetched_at: "2026-12-26T10:41:34.657503+00:00"
---

# AnyVFX

## 出来ること

- 短いエフェクトGIFを解析し、同じシーン内で動く単一のWebGL2フラグメントシェーダーを作るためのエージェント向け手順とツールを提供する。READMEによると、出力はShadertoyに貼り付けられる形式で、テクスチャやバッファを使わない。

## 目的・背景

- 参照クリップのフレーム、タイミング、露出カーブ、静止背景と動く要素を調べ、レイヤーごとのキーフレーム表からシェーダーを組み立て、レンダーを参照と比較する流れを示す。READMEは4つの例を掲載し、誤差値と例ごとの未一致点を説明している。

## 依存関係

- 手動チェックアウトではPython 3.9以降とshader-skillsが必要。README記載では、任意でffmpeg（60 fpsキャプチャ用）とglslangValidatorを利用できる。依存パッケージはrequirements.txtにあり、ChromiumはPlaywright経由で導入する手順が示されている。

## 実行条件

- 画像を読めてコマンドを実行できるエージェントが必要で、動画を見られるモデルは工程1に役立つとREADMEにある。Claude Code向けプラグインは初回利用時にPython、固定バージョンのパッケージ、Chromiumを準備すると説明されている。作者の実例レンダーと誤差測定はApple silicon搭載macOSで行われ、他環境は未特性評価。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 手動利用では、READMEの手順に従ってリポジトリとshader-skillsを取得し、仮想環境を作成してrequirements.txtをインストール、PlaywrightでChromiumを導入する。次に `python tools/new.py work/my-clip path/to/clip.gif` で作業フォルダーを作成し、エージェントに「Use SKILL.md to recreate work/my-clip/source.gif as a shader.」と依頼する。生成ごとに `compare.html` を確認して修正を依頼する。

## 変更履歴

- 2026-12-26: 初回登録
