---
name: "pixel-ai-chan"
genre: "link-asset"
url: "https://github.com/yiqiangchen2026/pixel-ai-chan"
repo: "yiqiangchen2026/pixel-ai-chan"
license: "unknown"
stars: 49
language: "Python"
created: "2026-12-20"
updated: "2026-12-20"
forks: 0
open_issues: 0
commits_30d: 1
commit_cadence: "monthly"
commits_90d: 1
size_kb: 1847
archived: false
flags: ["unverified"]
risk_notes: "The README identifies distinct licenses for character assets (CC BY-NC-SA 4.0), tools/viewer/docs (MIT), and mannequins (CC0 1.0); review the relevant license and attribution terms for each item. The repository license field is unknown in the supplied measurements. GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/dextune/status/2135555993710768255"]
fetched_at: "2026-12-23T04:37:46.845735+00:00"
---

# pixel-ai-chan

## 出来ること

- READMEでは、64×64 pxのピクセルキャラクター素材と、256×128 px（4列×2行）の左右向きSprite Sheetを提供すると説明しています。掲載済みのGemini娘にはWalk/Idleの素材とプレビューがあります。ローカルプレビューアーでは、キャラクター・動作・方向・拡大率・背景を切り替えられ、ペット巡遊をシミュレーションできるとしています。

## 目的・背景

- READMEによると、素材はピクセルゲーム、デスクトップ/IDE向けのピクセルペット、二次創作展示を想定しています。既存のピクセルキャラクター生成・抽出パイプラインとAI娘設定資料を基にしたプロジェクトと説明しています。

## 依存関係

- README記載の新キャラクター作成手順ではPython 3.10以上とPillow、NumPyを使用します。

## 実行条件

- ローカルプレビューはリポジトリのルートで `python3 -m http.server 8899` を実行し、ブラウザーからローカルサーバーを開く手順です。READMEではゲームエンジンやCSS/Canvasで表示する際、Nearest-Neighborによる整数倍拡大を推奨しています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 新キャラクター作成手順は、Python 3.10以上の仮想環境を作り、PillowとNumPyを入れ、テンプレートに沿ってref1とwalk/idle画像カードを `characters/<id>/raw/` に置きます。次に `tools/extract_nb3_strip.py` で透明な1×4 stripを抽出し、`tools/assemble_sheet.py` で左右向きSprite Sheetとメタデータを生成、`tools/make_preview_gif.py` でプレビュー画像を作成して、ROSTER.jsonとCREDITS.mdに登録します。コマンド例と引数はREADMEを参照してください。

## 変更履歴

- 2026-12-23: 初回登録
