---
name: "Zuanfilm Emulsion"
genre: "image-gen"
url: "https://github.com/zuanfilm/Zuanfilm-Emulsion"
repo: "zuanfilm/Zuanfilm-Emulsion"
license: "unknown"
stars: 8
language: "Python"
created: "2026-12-22"
updated: "2026-12-22"
forks: 2
open_issues: 0
commits_30d: 7
commit_cadence: "weekly"
commits_90d: 7
size_kb: 2794
archived: false
flags: ["unverified"]
risk_notes: "READMEに記載された機能・過去のホストテスト結果は作者側の説明であり、独立した実機検証ではありません。記載されたワークフローは第三者製カスタムノードやモデル資産を必要とする場合があります。ライセンスは取得済み情報で不明です。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-22"
first_seen: "2026-12-22"
sources: ["https://x.com/toyxyz3/status/2135381509670572193"]
fetched_at: "2026-12-22T16:47:06.022310+00:00"
---

# Zuanfilm Emulsion

## 出来ること

- ComfyUIで、VAEに合わせた写真調の色表現、Soft Focus、Textureを拡散サンプリング中のdenoised predictionに適用する。フィルム調の応答を選ぶほか、Film Strength、Anti-AI、Soft Focus、Textureを調整できる。内蔵AtlasコレクションとAtlas Switchも提供する。READMEによればTextureはランダムノイズや粒子を追加せず、潜在表現内の既存ディテールを調整する。

## 目的・背景

- 見た目の記述をVAE固有の幾何情報やモデル固有のサンプリングアダプターから分離し、VAEの潜在表現を使って写真調の色応答を適用する設計。フィルム名は創作上の見た目を示すもので、測定された感光特性やメーカー公認の再現を意味しないとREADMEに記載されている。

## 依存関係

- ComfyUI上で使う拡張として説明されている。README掲載の配布ワークフローは、第三者製カスタムノードやモデル資産を必要とする場合がある。追加の依存関係は提示されたREADME抜粋から確認できない。

## 実行条件

- 公開画像パイプラインは静止画向け。単一フレームの5D latent wrapperは静止画変換時にBCHWへ変換して戻す一方、複数フレームのlatentおよびdecoded sequenceは拒否するとREADMEに記載されている。個別のモデル、VAE、sampler、ComfyUI版すべてへの対応保証ではない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- README抜粋にはインストール手順の詳細が含まれていない。ComfyUIへの配置や起動方法はここでは確認できない。

## 変更履歴

- 2026-12-22: 初回登録
