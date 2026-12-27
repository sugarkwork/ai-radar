---
name: "MangaScreen JP"
genre: "image-gen"
url: "https://github.com/FURUYAN1234/ComfyUI-MangaScreen-JP"
repo: "FURUYAN1234/ComfyUI-MangaScreen-JP"
license: "MIT"
stars: 0
language: "Python"
created: "2026-10-20"
updated: "2026-12-25"
forks: 0
open_issues: 0
commits_30d: 5
commit_cadence: "weekly"
commits_90d: 13
size_kb: 7646
archived: false
flags: ["unverified"]
risk_notes: "QwenモデルにはコードのMITライセンスとは別の研究・評価条件があり、READMEは商用利用に別許諾が必要と記載。モデル重みは配布ZIPに含まれず、入力画像や他の重みの利用条件も別途確認が必要。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/FURUYAN123456/status/2132267674663281104"]
fetched_at: "2026-12-27T00:32:09.648826+00:00"
---

# MangaScreen JP

## 出来ること

- ComfyUI向けの漫画スクリーントーン加工ワークフロー。入力画像の幅・高さ・縦横比を保ち、内部の約2MP処理後に網点処理前の原寸へ戻すとREADMEに記載されています。日本語説明、編集可能な指示文とリセット機能、8項目の仕上げ調整があります。READMEはAI画像編集を含むため、画素内容や構図の完全一致は保証しないと説明しています。

## 目的・背景

- ashukae/ComfyUI-MangaScreenを土台にした非公式派生版。READMEによると、日本語操作と入力画像の原寸出力を追加し、原作のQwen-Image 2.1 Turbo 8-stepワークフローを継承しています。

## 依存関係

- ComfyUI coreにTextEncodeQwenImage21、QwenImage21Cache、ImageCompareが必要です。線画抽出のManga Lineartを使う場合はcomfyui_controlnet_auxを別途導入し、初回使用時に検出器の重みを取得します。READMEに挙げられたQwenのdiffusion model、text encoder、VAEは別途配置が必要で、ZIPには含まれません。

## 実行条件

- READMEの確認環境はComfyUI 0.37.0、frontend 1.53.6、RTX 5080 16 GB、WSL Ubuntuです。READMEはこれを最小要件ではなく確認済み環境としています。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README記載の手順: ZIPを展開し、ComfyUIを実行するPython環境から `python install.py --comfyui /absolute/path/to/ComfyUI --sample` と `python -m pip install -r requirements.txt` を実行。必要な3つのモデルをREADME指定の各フォルダーへ別途配置し、ComfyUIを再起動します。ワークフローを開いて入力画像を読み込み、モデルを選択して実行します。

## 変更履歴

- 2026-12-27: 初回登録
