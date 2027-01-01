---
name: "H3MD Character Sheet Designer"
genre: "image-gen"
url: "https://github.com/1113800942/ComfyUI-H3MD-Character-Sheet-Designer"
repo: "1113800942/ComfyUI-H3MD-Character-Sheet-Designer"
license: "AGPL-3.0"
stars: 23
language: "Python"
created: "2026-12-05"
updated: "2026-12-11"
forks: 5
open_issues: 0
commits_30d: 24
commit_cadence: "daily"
commits_90d: 24
size_kb: 471632
archived: false
flags: ["unverified"]
risk_notes: "READMEではWindows/LinuxのNVIDIA GPU環境をテスト済み、macOSは未テストとされる。各機能は試用済みとの作者記述がある一方、独立した実機検証は未実施。"
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/dextune/status/2138696700038697307"]
fetched_at: "2027-01-01T13:23:09.916613+00:00"
---

# H3MD Character Sheet Designer

## 出来ること

- ComfyUI内のパネルからキャラクター参照シートを作成するカスタムノード。公式READMEによると、単一ポートレート、Hero + 4、Head 2×2、全身2×2、ターンアラウンド、表情2×3、クローズアップ2×2など8種類のレイアウトを備える。顔画像に衣装・背景などの参照を加えて全身ベースを作り、他の視点やポーズのセルをそのベースから変更する。ポーズ・衣装ライブラリ、セル単位の再描画、1440p結果の4K化、H3 RefMod書き出しもREADMEに記載されている。

## 目的・背景

- キャラクターの複数ビューで人物・衣装・背景の一貫性を保った参照シートを、ComfyUIの単一パネルから作成する目的のツール。各セルの高さをそろえる一部レイアウトでは、全身画像をDWPoseの骨格情報で計測してから切り出し、小さい切り出しをVOSR2で拡大するとREADMEに説明されている。

## 依存関係

- 最低限、ComfyUIのQwen Image 2.1構成（ベースモデル、テキストエンコーダー、VAE、公式プロンプト拡張モデル）と、comfyui_controlnet_aux、マルチモーダル版llama-cpp-pythonが必要。0.16以降はプロンプト拡張機能が組み込まれ、ComfyUI-Prompt-Enhancerノードパックは不要。モデル名・配置先・サイズなどの詳細はREADMEが案内するMODELS_AND_NODES.mdを参照。

## 実行条件

- READMEではWindowsおよびLinuxのNVIDIA GPU環境でテスト済み、macOSは未テスト。ComfyUIのcustom_nodesフォルダーに配置し、ComfyUIを再起動して付属ワークフローを読み込む。セットアップ画面から不足するモデルやノードパックを確認・導入できる。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. リポジトリをComfyUI/custom_nodes/に配置する。
2. ComfyUIを再起動し、example_workflows/H3MD_Character_Sheet_Designer_0.17.jsonを読み込む。
3. パネル上部のSetupで不足項目を確認して導入し、必要なら再起動する。
4. Referencesで顔画像（任意で衣装・背景・小物）を追加し、レイアウト、速度（2/8/25 steps）、解像度（720p/1080p/1440p）を選んでRunを押す。

## 変更履歴

- 2027-01-01: 初回登録
