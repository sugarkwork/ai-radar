---
name: "ComfyUI-JanRT-Upscalers"
genre: "image-gen"
url: "https://github.com/JanRTstudio/ComfyUI-JanRT-Upscalers"
repo: "JanRTstudio/ComfyUI-JanRT-Upscalers"
license: "MIT"
stars: 7
language: "Python"
created: "2026-11-26"
updated: "2026-12-30"
forks: 2
open_issues: 0
commits_30d: 9
commit_cadence: "weekly"
commits_90d: 10
size_kb: 367
archived: false
flags: []
type: "repo"
added: "2027-01-01"
first_seen: "2027-01-01"
risk_notes: ""
sources: ["https://x.com/mapte_fireball/status/2126246410408595762"]
fetched_at: "2027-01-01T10:44:33.529446+00:00"
---

# ComfyUI-JanRT-Upscalers

## 出来ること

- ComfyUIで使う画像・動画アップスケーラーをまとめて提供する。READMEではKandinsky ImageSR 2.0 Flash、WinkyUpscaler 2、Steppe、Kandinsky VSR 2.0、ReCaVSR、旧版Kandinsky ImageSR 2.0用ノードを紹介している。Steppeはlatent向けの2倍アップスケーラー。Kandinsky VSR 2.0は動画を2倍または4倍にする手順が記載されている。

## 目的・背景

- READMEによると、モデル公開直後にコミュニティまたは開発元のノードパックしかなかったため、各コードを確認したうえで別パックとしてまとめた。ComfyUI本体にモデル用ノードが追加された場合は、本体のノードを優先するよう案内している。

## 依存関係

- READMEの導入手順はComfyUIのcustom_nodesにリポジトリを配置し、requirements.txtをインストールして再起動するもの。requirements.txtに記載される依存はKandinsky VSR向けのloguru、omegaconf、pydantic。モデルごとに指定された重みやVAEも必要となる。

## 実行条件

- READMEではComfyUI v0.46.0以降が必要で、Flashにはv0.50.0以降が必要とされる。ReCaVSRは2026年後半のcore attentionとcomfy-kitchen kernelsを使うため、古いComfyUIでは該当ノードが読み込まれない場合がある。Windows portable版ではComfyUI付属Pythonで依存をインストールする手順が記載されている。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- ComfyUI/custom_nodesで`git clone --branch v0.3.0 https://github.com/JanRTstudio/ComfyUI-JanRT-Upscalers`を実行し、`pip install -r ComfyUI-JanRT-Upscalers/requirements.txt`の後にComfyUIを再起動する。ノードはJanRT/upscaleに表示される。重みはREADMEのモデル別案内に従って手動配置する。

## 変更履歴

- 2027-01-01: 初回登録
