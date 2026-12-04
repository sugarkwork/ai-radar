---
name: "ComfyUI-BEN3"
genre: "image-gen"
url: "https://github.com/yebisu0529-ship-it/ComfyUI-BEN3"
repo: "yebisu0529-ship-it/ComfyUI-BEN3"
license: "unknown"
stars: 9
language: "Python"
created: "2026-12-02"
updated: "2026-12-02"
forks: 0
open_issues: 0
commits_30d: 3
commit_cadence: "monthly"
commits_90d: 3
size_kb: 3132
archived: false
flags: ["unverified"]
risk_notes: "GitHub API上のlicenseはunknownです。READMEではノード統合などをMIT Licenseと説明していますが、第三者ライセンス条件が適用される場合があり、重みにはDINOv3 Licenseが適用されると記載されています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-04"
first_seen: "2026-12-04"
sources: ["https://x.com/studio_yebisu/status/2128035172268535977"]
fetched_at: "2026-12-02T15:42:21.377197+00:00"
---

# ComfyUI-BEN3

## 出来ること

- BEN3チェックポイントを読み込み、画像バッチや動画フレーム列の背景除去を行うComfyUIカスタムノードです。出力は透過RGBA、または黒・白・緑・指定色を合成したRGBから選べ、MASKも出力します。精度はauto/fp16/bf16/fp32、推論解像度は256〜2048、バッチサイズは1〜64に設定できます。

## 目的・背景

- BEN3（Background Erase Network）をComfyUIから利用するためのノード統合です。README記載のサンプル出力にはCUDA GPUで生成した切り抜き例があります。

## 依存関係

- READMEでは`transformers>=4.56.0`が必須とされています。その他のパッケージはリポジトリの`requirements.txt`からインストールする手順です。

## 実行条件

- ComfyUI >= 0.21.0を推奨。CPU推論はfp32で実行されます。CUDAではautoがfp16を使用し、bf16がGPUで未対応の場合はfp16へフォールバックするとREADMEに記載されています。モデル重みは`ComfyUI/models/background_removal/`へ配置するか、ローダーの`auto:`プリセットで取得します。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUIの`custom_nodes`でリポジトリをcloneし、`pip install -r requirements.txt`を実行してComfyUIを再起動します。重みを`ComfyUI/models/background_removal/`に配置するか、BEN3 Model Loaderの`auto:`プリセットを選び、BEN3 Remove Backgroundノードへ画像を渡します。

## 変更履歴

- 2026-12-04: 初回登録
