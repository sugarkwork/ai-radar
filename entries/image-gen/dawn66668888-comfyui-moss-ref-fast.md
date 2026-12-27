---
name: "ComfyUI MOSS Ref Fast"
genre: "image-gen"
url: "https://github.com/dawn66668888/ComfyUI-MOSS-Ref-Fast"
repo: "dawn66668888/ComfyUI-MOSS-Ref-Fast"
license: "unknown"
stars: 6
language: "Python"
created: "2026-12-22"
updated: "2026-12-26"
forks: 0
open_issues: 0
commits_30d: 11
commit_cadence: "weekly"
commits_90d: 11
size_kb: 23555
archived: false
flags: ["unverified"]
risk_notes: "READMEは重みの配布先をHugging Faceとして案内していますが、この確認では配布物の利用条件を確認していません。README記載の性能や顔の一貫性に関する説明は独立検証されていません。依存関係、実行環境の詳細、対応言語はREADMEから確認できません。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-27"
first_seen: "2026-12-27"
sources: ["https://x.com/SlipperyGem/status/2137123989327908963"]
fetched_at: "2026-12-27T11:38:03.186552+00:00"
---

# ComfyUI MOSS Ref Fast

## 出来ること

- READMEでは、ComfyUIの「MOSS Ref Fast」ノードに参照画像とLoRA形式のadapterを指定し、参照画像を生成に使う手順を案内しています。対象例としてキャラクター、服装、表情、画風を挙げています。作者は写実・アニメ調やテクスチャの再現、8ステップ加速を説明していますが、これらの効果は独立検証されていません。

## 目的・背景

- READMEは、参照画像を使うことで多数のキャラクターLoRAに頼らず一貫性を得る用途を掲げています。これはリポジトリ作者による説明です。

## 依存関係

- README記載の手順ではComfyUI、MOSS-Imageのbaseモデル、VAE、参照用LoRAを使います。LoRAはREADMEが案内するHugging Face配布先から取得し、指定のComfyUIモデルフォルダへ置く構成です。追加の依存パッケージはREADMEに記載されていません。

## 実行条件

- READMEはMOSS-Image baseモデルの使用を推奨し、SFT版では顔の特徴に不一致が生じる場合があると説明しています。例示されたワークフローはDMD2 Turbo LoRA、8 steps、CFG 1.0、euler、simpleを使います。OSや必要なハードウェアの要件はREADMEに記載されていません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 1. README記載のLoRA重みを取得し、`ComfyUI/models/loras/moss/`に配置します。
2. ComfyUIで`MOSS Ref Fast`ノードを追加し、model、vae、参照画像、adapterを接続します。
3. READMEの推奨例では、baseモデルの後に`moss_base_8step_dmd2` LoRA、続いて`MOSS Ref Fast`を接続し、KSamplerをsteps=8、cfg=1.0、euler、simpleに設定します。
4. `strength`、`ref_end`、`ref_megapixels`などを必要に応じて調整します。値の意味と推奨範囲はREADMEのパラメータ表を参照してください。

## 変更履歴

- 2026-12-27: 初回登録
