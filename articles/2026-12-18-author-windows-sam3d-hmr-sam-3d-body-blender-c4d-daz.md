---
name: "Windowsアプリ「SAM3D-HMR」：SAM 3D Bodyで画像からポーズ付き人体を作り、Blender・C4D・Dazへ送る"
genre: "article"
url: "https://vfx-desk.com/articles/i-wrapped-metas-sam3d-body-into-a-1click-windows"
published: "2026-12-18"
flags: ["unverified"]
risk_notes: "手順、対応環境、処理時間、機能説明は記事とリンク先READMEの記載に基づく。実機での動作と再現性は未確認。処理時間はREADME記載のRTX 3060 Ti等の条件に基づく作者側の数値で、独立測定ではない。"
type: "article"
added: "2026-12-23"
first_seen: "2026-12-23"
sources: ["https://x.com/VFXDESK/status/2135267029854949425"]
fetched_at: "2026-12-23T23:48:26.840163+00:00"
---

# Windowsアプリ「SAM3D-HMR」：SAM 3D Bodyで画像からポーズ付き人体を作り、Blender・C4D・Dazへ送る

## テーマ

- MetaのSAM 3D BodyをWindowsデスクトップアプリから使い、人物画像1枚をポーズ付き人体メッシュ、リグ、カメラに変換する手順と、Blender・Cinema 4D・Daz Studio向けの出力を紹介する記事。

## 著者の主張

- 記事は、Windows 10/11 64-bit、NVIDIA GPU（VRAM約8GB）、約10GBの空き容量を要件として挙げる。初回にAuto Setupを実行し、モデル等を取得した後、画像をドラッグして出力先を選び実行する。BlenderとCinema 4Dでは事前にプラグインを導入して再起動する。README記載の条件では、初回ロード後の処理は画像1枚あたり約3〜10秒。出力にはGLB、Blender、Cinema 4D、Daz Studio 6のGenesis 8/9へのポーズ転送があるという。

## 裏取り・注意点

- 記事は公開日と手順を含む一次資料として確認した。対象アプリの作者リポジトリREADMEにも、Windows要件、NVIDIA GPU、Auto Setup、出力先、対応DCCバージョン、制約の記載がある。記事中の速度はREADME記載値で、独立実測ではない。READMEは表情、動画からのアニメーション生成に非対応とし、複数人画像、遮蔽、カメラ推定、Dazの骨格差などの制約も説明する。実機での動作・再現性は未確認。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事（公開日・手順・説明）: https://vfx-desk.com/articles/i-wrapped-metas-sam3d-body-into-a-1click-windows
作者の公式README（アプリ仕様・要件・制約）: https://github.com/M-Jigar/SAM3D-HMR-App
基盤モデルの公式リポジトリ: https://github.com/facebookresearch/sam-3d-body

## 変更履歴

- 2026-12-23: 初回登録
