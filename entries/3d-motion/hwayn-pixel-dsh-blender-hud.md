---
name: "dsh-blender-HUD"
genre: "3d-motion"
url: "https://github.com/Hwayn-pixel/dsh-blender-HUD"
flags: ["unverified"]
risk_notes: "READMEによるとBlender側のsocket橋は認証なし。9876番ポートを外部公開しないこと。段階的モデリングはプロンプトによる指示で、実行順序は保証されない。"
repo: "Hwayn-pixel/dsh-blender-HUD"
stars: 3
forks: 0
open_issues: 0
size_kb: 1920
language: "C#"
created: "2026-12-13"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 4
commits_90d: 4
commit_cadence: "weekly"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2133449616846631319"]
fetched_at: "2026-12-25T06:34:58.186576+00:00"
---

# dsh-blender-HUD

## 出来ること

- Blenderに連動する会話・ツール実行履歴の浮動パネルと入力欄を表示する。DSHのモデルと推論強度を選択し、5段階のモデリング詳細度を指定できる。`blender_exec` はBlender主スレッドでPythonを実行し、`blender_scene` はシーンを読み取る。`blender_screenshot` はカメラからレンダリングするため、シーンにカメラが必要。

## 目的・背景

- DSHの会話と作業状況をBlenderの作業画面から確認するための拡張。作者は、段階的モデリングを有効にすると基本形、比率、構造、面取り・細分化、材質、照明・カメラ・確認の順に作業するようモデルへ指示すると説明している。

## 依存関係

- READMEではhostプラグインはNode.js組み込みモジュールを使用し、HUDと画面遷移は.NET Framework 4.xとWPF、Blender側のaddonはBlender付属Pythonを使用するとしている。

## 実行条件

- Windows 10/11、DeepSeek Harnessデスクトップ版0.2.2以降、Blender 4.x/5.x、.NET Framework 4.x。作者の開発環境はDSH 0.2.2-rc.5とBlender 5.2.2。HUDはWindows x64向けの配布物に同梱される。複数画面・混在DPIは体系的に確認されていないとREADMEに記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. Blenderの設定から `blender-addon/blender_mode_bridge.py` をディスクからインストールし、Blender Mode Bridgeを有効化する。3DビューでNキーを押し、Blender Modeパネルの `127.0.0.1:9876` の待受表示を確認する。
2. DSHプラグインを `pnpm add dsh-blender-hud` で導入し、profileの `dsh.profile.bundles` に追加してDSHを再起動する。
3. Blenderを起動した状態でDSH入力欄横のBlenderボタンを押す。段階的な作業を指示する場合は「細節 → モデリング過程」を有効化する。

## 変更履歴

- 2026-12-25: 初回登録
