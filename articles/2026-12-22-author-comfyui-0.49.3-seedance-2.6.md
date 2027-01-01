---
name: "ComfyUI 0.49.3の追加ノードとSeedance 2.6"
genre: "article"
url: "https://vfx-desk.com/articles/yt-yu1d-phay48"
published: "2026-12-22"
flags: ["unverified"]
risk_notes: "記事は動画字幕と一部の画面を確認した解説であり、追加ノードの実機動作を検証していない。記事が紹介する複数ノードの個別仕様、Colabノートブックの内容、各サービスの生成物の商用条件は記事内でも未確認。Seedance 2.6の公式導入文書はComfyUI 0.49.4以降を案内しており、記事の0.49.3追加という説明と利用可能な導入版を区別すること。"
type: "article"
added: "2027-01-01"
first_seen: "2027-01-01"
sources: ["https://x.com/VFXDESK/status/2138767660150382594"]
fetched_at: "2027-01-01T07:44:53.998174+00:00"
---

# ComfyUI 0.49.3の追加ノードとSeedance 2.6

## テーマ

- ComfyUI 0.49.1〜0.49.3で追加された動画生成・3D関連ノードと、Seedance 2.6の機能や使い方をEye For AIの解説動画をもとに整理した記事。記事にはノードの用途、公式作例、4Kの前に720pで試すという助言、記事側のクレジット比較が含まれる。

## 著者の主張

- 記事は、粗い3Dレイアウトを映像化するLTX Layout to Render、動画から対象を選んでマットを抜くLTX AlphaGen、写真から3Dモデルを作るSeed3D、RodinのリギングやSmart Low-Polyなどを紹介する。また、Seedance 2.6では音声付きで4〜30秒の動画を720p・1080p・4Kで生成でき、4K生成1回分のクレジットで720pを4回試せる条件があるとしている。後者は記事が公式料金表の式に16:9・5秒・参照動画なしを当てはめた計算で、サービスの実請求額そのものではない。

## 裏取り・注意点

- ComfyUI公式文書はSeedance 2.6の4〜30秒、720p・1080p・4K、音声生成設定を案内し、利用開始手順ではComfyUI 0.49.4以降への更新を求めている。Partner Nodesは外部APIサービスを使い、Comfyアカウントへのログインと正のクレジット残高が必要と公式文書にある。記事は紹介したノードを実行しておらず、Colabで確認したとするのはOffset Imageのみ。生成品質や作例の再現性、各サービスの商用条件は独立確認されていない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文: https://vfx-desk.com/articles/yt-yu1d-phay48
ComfyUI Seedance 2.6公式文書: https://docs.comfy.org/tutorials/partner-nodes/bytedance/seedance-2-6
ComfyUI Partner Nodes公式文書: https://docs.comfy.org/tutorials/partner-nodes/overview

## 変更履歴

- 2027-01-01: 初回登録
