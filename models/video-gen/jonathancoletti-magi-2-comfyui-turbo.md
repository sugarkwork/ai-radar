---
name: "MAGI-2-ComfyUI-Turbo"
genre: "video-gen"
url: "https://huggingface.co/JonathanColetti/MAGI-2-ComfyUI-Turbo"
model: "JonathanColetti/MAGI-2-ComfyUI-Turbo"
license: "other"
flags: ["unverified"]
risk_notes: "評価結果と性能値は作者のREADMEに記載された測定・評価で、独立検証ではない。対象Hugging Faceページ本文を取得できず、配布ページ固有のファイル一覧や個別ライセンス表示は確認できなかった。作者READMEはMAGI Model Community Licenseの非商用条件を示している。"
downloads: 0
likes: 15
created: "2026-12-30"
updated: "2026-12-31"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/toyxyz3/status/2138553697269633053"]
fetched_at: "2026-12-31T12:03:53Z"
---

# MAGI-2-ComfyUI-Turbo

## 出来ること

- 作者のREADMEでは、MAGI-2の混合エキスパート（MoE）から使用頻度の低いエキスパートを除いたComfyUI向けモデルとして説明されている。作者の説明によると、テキストから音声付き動画を生成し、READMEに記載された設定では5秒・640×352の生成を想定する。

## 目的・背景

- 作者は、元のMAGI-2が大きく家庭用PCで扱いにくいことに対し、エキスパートの使用状況を記録して低使用率の部分を除去し、生成への影響を評価する方法を提示している。作者READMEによると、25%のエキスパートを除去し、削減後モデルのサイズは87 GB。サイズ削減の大部分は別作者によるQTIP圧縮で、この候補の作者によるエキスパート除去とは別の処理。作者の24プロンプト評価では、音声類似度は保たれる一方、発話の誤りが増えたと報告されている。

## 収録ファイル

- 配布ページ本文を取得できず、収録ファイルは確認できなかった。

## 実行条件

- 作者READMEのセットアップ説明では、NVIDIA GPU 8 GB、RAM 32 GB、空き容量115 GBの高速SSDが必要とされる。インストール手順はLinuxで試したと記載され、Windowsでは未検証。実行時の性能値は作者報告であり独立測定ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- 作者の公開READMEでは、ComfyUI/custom_nodes内に作者リポジトリを取得し、`python Video-Model-Compressor/setup_magi2_lite.py`を実行する手順を案内している。Windowsでは同梱の`setup_magi2_lite.bat`を使う説明もある。セットアップ後にComfyUIを再起動し、`Workflow > Browse Templates > Video-Model-Compressor > magi2_lite25_t2v_8step`を開いて実行する。モデルの取得を伴うため、ここでは実行していない。

## 変更履歴

- 2026-12-31: 初回登録
