---
name: "Comfy Tatami: Open-weight PBR Material Estimation, Free for Commercial Use"
genre: "article"
url: "https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material"
published: "2026-12-16"
flags: ["unverified"]
risk_notes: "記事に記載された機能、商用利用条件、手順はComfyの説明に基づきます。独立した動作確認や実用性・再現性は未確認です。"
type: "article"
added: "2026-12-18"
first_seen: "2026-12-18"
sources: ["https://x.com/alexisrolland/status/2133307244985147838"]
fetched_at: "2026-12-18T03:15:10.757159+00:00"
---

# Comfy Tatami: Open-weight PBR Material Estimation, Free for Commercial Use

## テーマ

- Comfy Tatamiを使い、テクスチャ画像からPBRマップを推定する方法と、シームレスなテクスチャを含むマテリアル生成ワークフローを紹介するComfy公式ブログ記事。

## 著者の主張

- 記事によると、Comfy TatamiはQwen-Image-Edit-2509向けに調整したMarigold V2のLoRA群で、テクスチャ画像からベースカラー、ノーマル、ハイト、ラフネス、アンビエントオクルージョンの5種類のマップを生成する。メタルネスは生成しない。Comfyは重みをApache-2.0で公開し、商用利用可能と説明している。\n\n記事記載のComfyUI手順: ComfyUIを0.49.0以上に更新し、テンプレートライブラリで「Comfy Tatami: Image to Material」または「Comfy Tatami: Text to Material」を検索する。Comfy-Org/Comfy-Tatamiのモデル重みを用意し、画像を読み込むかプロンプトを入力して実行する。テキストから始める場合は、対応する画像モデルとシームレスタイリングノードでテクスチャを生成し、その画像をTatamiに渡して5種類のマップを作成する。出力を保存してゲームエンジンやDCCツールに取り込む。\n\nComfy Desktopの場合、バージョン1.3.0以上を使い、AppsからTexture Generatorを開き、入力を設定してMake materialを実行する。これらは記事に記載された手順であり、独立した再現確認ではない。

## 裏取り・注意点

- 公式記事は、平坦なトップダウンのテクスチャを想定し、フルシーン写真には適さないと説明している。また、2K解像度で最もよく動作し、より高解像度でもある程度動作すると述べる。品質比較や処理時間を含む性能の記述は記事著者側の報告で、独立実測ではない。記事ではエンドツーエンドのワークフローがRTX Sparkで約130秒とされる。商用利用可との説明は記事記載のライセンス情報に基づく。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Comfy公式ブログ記事: https://blog.comfy.org/p/comfy-tatami-open-weight-pbr-material

## 変更履歴

- 2026-12-18: 初回登録
