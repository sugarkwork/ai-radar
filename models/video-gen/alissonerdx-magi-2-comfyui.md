---
name: "MAGI-2-ComfyUI W4A8量子化モデル"
genre: "video-gen"
url: "https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI"
model: "Alissonerdx/MAGI-2-ComfyUI"
license: "other"
downloads: 0
likes: 231
created: "2026-12-28"
updated: "2026-12-31"
flags: ["unverified"]
risk_notes: "商用利用には別途書面による許諾が必要とライセンスに記載。W4A8本体は約256 GiB、テキストエンコーダーは約17 GiBで、推奨VRAM値だけでは実行に必要なストレージ・RAM等を判断できない。READMEの性能・VRAM値は配布者の報告で、独立検証は未確認。"
type: "model"
added: "2026-12-31"
first_seen: "2026-12-31"
sources: ["https://x.com/mapte_fireball/status/2138035969517609046"]
fetched_at: "2026-12-31T13:02:56.428372+00:00"
---

# MAGI-2-ComfyUI W4A8量子化モデル

## 出来ること

- 配布者のREADMEによると、MAGI-2とQwen3.5-27BをW4A8量子化した重みをComfyUIで利用できる。テキストからの動画生成、画像からの動画生成、参照情報を使った動画生成向けのワークフロー例が案内されている。異なるプロンプトを1〜16本まとめて処理する機能も記載されている。性能・VRAMの数値は配布者による報告。

## 目的・背景

- 配布者は、元モデルをW4A8量子化し、NVMeストリーミング等を使って限られたVRAMの環境でも実行する構成として公開している。READMEには8〜32 GB VRAM向けの構成案があるが、実行可否はGPU以外の条件にも左右される。

## 収録ファイル

- モデルカードにはMAGI-2量子化重み（単一ファイルまたは分割形式）、Qwen3.5-27B量子化テキストエンコーダー、設定・音声統計ファイルが記載されている。ComfyUI用ノードとワークフローはリンク先GitHubリポジトリの別配布物。補助VAE等も別途必要とされる構成がある。

## 実行条件

- ComfyUIと配布者のカスタムノードが必要。モデルカードは各ファイルの配置先と補助モデルを案内している。README記載の低VRAM構成やベンチマークは配布者の説明であり、独立した環境での再現性は未確認。ライセンスはMAGI Model Community License Agreementで、商用利用には別途書面許諾が必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 使い方

- READMEの案内では、ComfyUIのcustom_nodesへ公式ノードリポジトリを配置し、requirementsをインストールしてからdownload_models.pyでモデルを取得する。モデル重みを指定フォルダへ置き、配布されているexamplesのワークフローを読み込む。ダウンロードやコード実行は行っていない。

## 変更履歴

- 2026-12-31: 初回登録
