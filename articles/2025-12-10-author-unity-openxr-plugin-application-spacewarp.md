---
name: "Unity OpenXR Plugin: Application SpaceWarpを有効化して使うワークフロー"
genre: "article"
url: "https://docs.unity3d.com/Packages/com.unity.xr.openxr@1.16/manual/features/spacewarp/spacewarp-workflow.html"
published: "2025-12-10"
flags: ["unverified"]
risk_notes: "手順と機能説明はUnity公式マニュアルの記載。実機での動作や性能効果は独立検証していない。必要条件や動作はXRデバイスの仕様に依存する。"
type: "article"
added: "2026-12-07"
first_seen: "2026-12-07"
sources: ["https://x.com/tokufxug/status/2120898621529071698"]
fetched_at: "2026-12-07T20:37:21.317317+00:00"
---

# Unity OpenXR Plugin: Application SpaceWarpを有効化して使うワークフロー

## テーマ

- Unity OpenXR Plugin 1.16.1のApplication SpaceWarpを有効化し、実行時に制御する公式ワークフロー。

## 著者の主張

- Unityの説明では、EditorのXR Plug-in Managementで対象デバイスのOpenXR機能グループを有効にし、OpenXR設定のAll FeaturesからApplication SpaceWarpを有効化する。さらに実行時にSpaceWarpFeature.SetSpaceWarp(bool)で機能をオンにし、必要なデバイスでは毎フレームSetAppSpacePosition(Vector3)およびSetAppSpaceRotation(Quaternion)でカメラ位置・回転を更新する。記事にはメインカメラに付けるMonoBehaviourのC#例がある。

## 裏取り・注意点

- Unity公式ページで確認した手順とコード例を掲載。Unityは、カメラ位置・回転の更新が必要かはヘッドセットによって異なるためデバイス仕様を確認するよう記載している。またAndroid XRのモーションベクトルは右手系NDCを使用し、右手系NDCのサポートにはUnity 6000.1.13f1以降とOpenXR 1.15.1以降が必要と説明している。記事の手順・機能説明は公式資料に基づくが、実機での動作や性能効果は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- Unity公式マニュアル「Enable and use Application SpaceWarp」（OpenXR Plugin 1.16.1）。https://docs.unity3d.com/Packages/com.unity.xr.openxr@1.16/manual/features/spacewarp/spacewarp-workflow.html

## 変更履歴

- 2026-12-07: 初回登録
