---
name: "ComfyUI-H3-Context-Chain"
genre: "video-gen"
url: "https://github.com/javawock7618/ComfyUI-H3-Context-Chain"
repo: "javawock7618/ComfyUI-H3-Context-Chain"
license: "unknown"
stars: 6
language: "JavaScript"
created: "2026-12-03"
updated: "2026-12-08"
forks: 1
open_issues: 0
commits_30d: 12
commit_cadence: "weekly"
commits_90d: 12
size_kb: 192
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された長尺生成、画質、速度、VRAM使用量などの効果は作者の説明であり、独立した実機検証は未確認です。ライセンスは不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-09"
first_seen: "2026-12-09"
sources: ["https://x.com/javawock7618/status/2130149587960877168"]
fetched_at: "2026-12-09T03:55:05.535460+00:00"
---

# ComfyUI-H3-Context-Chain

## 出来ること

- 公式READMEは、ComfyUI向けMiniMax-H3 Ref2VAカスタムノードとして、連鎖型Context Windows、Pass 2のLatent Upscale分割、音声駆動生成、CPU LRUキャッシュを備えると説明しています。単体ノードと、ネイティブContext Windowsの代替として使うStandaloneノードが含まれます。

## 目的・背景

- READMEによると、chained-ccwはウィンドウを順に処理し、重複境界を次のウィンドウへ引き継ぐ方式です。Pass 2の分割設定をPass 1と独立して選べる設計も説明されています。効果や性能に関する記述はREADMEの作者による説明です。

## 依存関係

- READMEではComfyUI向けカスタムノードとして説明されています。個別の依存パッケージや必要なモデルの完全な一覧は、提示されたREADMEの範囲から確認できません。

## 実行条件

- READMEはNodes 1.0およびNodes 2.0（Frontend 1.61+）への対応を掲げています。実際の実行環境や必要なモデル、ハードウェア条件の詳細は提示資料だけでは確認できません。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- 公式READMEのQuick Usage Guideでは、基本ノードにmodel、clip、vae_video、vae_audioを接続し、必要に応じてlatent_upscale_modelやoptical_flow_model、参照メディアまたは外部入力を接続します。Dur、Width、Height、Fuse、Up Fuseを設定し、Global Promptとウィンドウごとのプロンプトを入力します。音声駆動モードでは音声をref_audio_1に接続し、SAMPLER & UPSCALEでAudio 1 Modeを選択します。

## 変更履歴

- 2026-12-09: 初回登録
