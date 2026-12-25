---
name: "Pixagon"
genre: "image-gen"
url: "https://github.com/blkdmr/pixagon"
repo: "blkdmr/pixagon"
license: "Apache-2.0"
stars: 7
language: "Python"
created: "2026-11-18"
updated: "2026-11-19"
forks: 0
open_issues: 0
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 12
size_kb: 337
archived: false
flags: ["unverified"]
risk_notes: "READMEによると、ローカルモデルのWindows・macOSでの実機テストはまだ十分でない。LinuxでOpenRouterを使った一連の動作は実施済みと記載されている。"
type: "repo"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/dextune/status/2136416677327687936"]
fetched_at: "2026-12-25T13:13:29.096691+00:00"
---

# Pixagon

## 出来ること

- Aseprite内で、テキストプロンプトからスプライトを生成し、既存画像を指示で編集し、選択範囲だけを描き直せます。同じ対象を別角度から生成する機能もあります。出力にはパレット量子化、背景除去、任意の左右対称処理、キャンバスへのフィットを行うとREADMEに記載されています。採用した結果は新しいレイヤーとして挿入され、既存ピクセルは変更しないとの説明です。

## 目的・背景

- Asepriteから離れずにAIスプライト生成・編集を行う拡張機能です。ローカルGPU実行またはOpenRouter経由のクラウド実行を選べます。

## 依存関係

- Aseprite 1.3以降が必要です。ローカル実行ではFLUX.2 Klein 4Bをセットアップ時に取得し、uvとPython環境もセットアップ時に導入するとREADMEに記載されています。OpenRouter実行にはAPIキーが必要です。

## 実行条件

- Windows、Linux、macOSに対応するとREADMEに記載されています。ローカル実行はNVIDIA GPU（VRAM 12 GB以上。8 GBは低速のLegacyモード）またはApple Silicon（M1以降、macOS 14以降）を想定し、RAM 16 GB以上とモデル用ディスク約15 GBが必要です。Linuxでローカル実行する場合はCUDA 12.8対応NVIDIAドライバーが必要です。CPUフォールバック、AMD GPU、Intel Macでのローカル実行には対応しないとの説明です。OpenRouter実行はAsepriteが動く環境で利用可能とされています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 拡張機能ファイルをダブルクリックするか、Asepriteの Edit > Preferences > Extensions > Add Extension から追加します。SpriteメニューのPixagon Setup...を開き、Local GPUまたはOpenRouterを選んでInstallを実行します。OpenRouterを選ぶ場合はAPIキーを入力して保存します。セットアップ後、Pixagon...からパネルを開き、タスク・ビュー・対象・サイズ・バリエーション数を設定してRunを押します。結果ウィンドウから採用する画像を選ぶと、新しいレイヤーとして挿入されます。

## 変更履歴

- 2026-12-25: 初回登録
