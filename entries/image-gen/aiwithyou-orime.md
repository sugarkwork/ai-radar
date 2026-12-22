---
name: "Orime — ComfyUI Canvas"
genre: "image-gen"
url: "https://github.com/AiWithYou/orime"
flags: ["unverified"]
risk_notes: "開発初期版。カスタムノードの互換性は個別確認が必要。モデルは別途用意し、各配布元の利用条件に従う。任意のノード構成の簡易設定への逆変換、画像レイヤー管理、テキスト描画、複数人利用は未実装。"
repo: "AiWithYou/orime"
stars: 0
forks: 0
open_issues: 0
size_kb: 1090
language: "JavaScript"
created: "2026-11-13"
updated: "2026-12-13"
archived: false
license: "MIT"
commits_30d: 6
commits_90d: 8
commit_cadence: "weekly"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/AiWithYou1/status/2122577080009568552"]
fetched_at: "2026-12-22T14:33:08.224662+00:00"
---

# Orime — ComfyUI Canvas

## 出来ること

- ComfyUIに接続して画像生成・マスク編集、複数LoRAの追加、生成履歴の確認、workflow JSONの読み書きを行う。実際のComfyUIノード画面へ切替可能。対応する追加ノードとモデルを導入すると、SVG変換、音楽生成、日本語読み上げも利用できるとREADMEは説明している。

## 目的・背景

- ComfyUIのノード操作をローカルWebUIのキャンバスから扱い、必要に応じて元のノード画面で編集する。Rustは画面配信と接続を担当し、画像生成はComfyUI/Pythonが担当する。

## 依存関係

- Rust stable、対象モデルに対応するComfyUI、モデル本体が必要。画像生成の動作基準はComfyUI 0.48.0。画面を変更する場合はNode.js 22.12以降とnpmも必要。追加機能には対応カスタムノードとモデルが必要で、モデルは同梱されない。

## 実行条件

- ローカルPC向け。ComfyUIの標準接続先は127.0.0.1:8188。Windows用の起動・終了スクリプトが用意されている。手動起動はcargo run --release。接続先と画面ポートはCOMFY_URL、CANVAS_PORTで変更できる。キャンバス編集画像は最大21MP。

対応言語: 不明（確認資料に明記なし）。
日本語対応: Irodori-TTS-v5-Smallによる日本語読み上げ入力。v5対応のComfyUI-IrodoriTTSと依存パッケージ、モデル等が必要。（出典: https://github.com/AiWithYou/orime）

## 最短手順

- 1. 対象モデルに対応したComfyUIとモデルを用意し、ComfyUIを127.0.0.1:8188で起動する。
2. Windowsではstart-orime.batまたは./start-orime.ps1を実行する。手動起動はcargo run --release。
3. ブラウザーで画面を開き、設定でモデルファイルを選ぶ。
4. プロンプトを入力してCtrl+Enterで生成する。結果を編集するときは「編集に使う」を押す。

## 変更履歴

- 2026-12-22: 初回登録
