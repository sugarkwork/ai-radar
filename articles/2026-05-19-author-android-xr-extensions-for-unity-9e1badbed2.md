---
name: "Android XR Extensions for Unity のパフォーマンス設定ガイド"
genre: "article"
url: "https://developer.android.com/develop/xr/unity/performance/androidxr-extension-settings?hl=ja"
published: "2026-05-19"
flags: []
type: "article"
added: "2026-12-07"
first_seen: "2026-12-07"
risk_notes: ""
sources: ["https://x.com/tokufxug/status/2120898771953598697"]
fetched_at: "2026-12-07T20:38:03.376306+00:00"
---

# Android XR Extensions for Unity のパフォーマンス設定ガイド

## テーマ

- UnityでAndroid XR向けアプリを開発する際の、Android XR Extensionsを使ったSpaceWarp、Vulkanサブサンプリング、遅延ラッチの設定方法。

## 著者の主張

- Googleのガイドは、Android XR Extensionsパッケージを前提として、SpaceWarpとVulkanサブサンプリングでフレームレートやGPU負荷を改善し、遅延ラッチでレンダリング遅延を短縮できると説明している。SpaceWarpについては、前フレームのモーションベクトルと深度データを使い、フレームを1つおきに合成すると説明している。これらはガイドに記載された機能・効果の説明であり、独立した実測結果ではない。

## 裏取り・注意点

- 公式ガイドの前提条件は、Unityプロジェクトの設定を完了し、Android XR Extensions for Unityパッケージをインポートしていること。SpaceWarpはUnityのEdit > Project SettingsからXR Plug-in Managementを開き、対象XRデバイスのタブにあるOpenXR Feature GroupsでApplication SpaceWarpを有効にする。シェーダーがモーションベクトルをサポートする必要がある。VulkanサブサンプリングはXR Plug-in Management > OpenXRからAndroid XR (Extensions): Session Managementの歯車アイコンを開き、Subsampling (Vulkan)を有効にする。遅延ラッチは実行時に有効化する例としてXRDisplaySubsystem.MarkTransformLateLatchedを使うC#コードが掲載されている。実用時の性能改善や再現性は独立検証していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- [Android XR 拡張機能の設定を使用して、フレームレートを向上させ、GPU の負荷とレンダリング レイテンシを削減する（Android Developers、日本語）](https://developer.android.com/develop/xr/unity/performance/androidxr-extension-settings?hl=ja) — 公開日確認と設定手順の出典。ページ記載の最終更新日は2026-05-19 UTC。

## 変更履歴

- 2026-12-07: 初回登録
