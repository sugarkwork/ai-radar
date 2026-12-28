---
name: "Match3 Game in Unity"
genre: "other"
url: "https://github.com/daltonbr/Match3"
repo: "daltonbr/Match3"
license: "MIT"
stars: 478
language: "C#"
created: "2018-07-19"
updated: "2026-11-22"
forks: 120
open_issues: 2
commits_30d: 0
commit_cadence: "monthly"
commits_90d: 9
size_kb: 10894
archived: false
flags: ["unverified"]
risk_notes: "READMEはUnity 6000.3.29f1 LTS向けのプラットフォーム条件と配布物の第三者素材ライセンスを記載している。記載された各プラットフォームでの実機動作は独立確認していない。"
type: "repo"
added: "2026-12-28"
first_seen: "2026-12-28"
sources: ["https://x.com/dextune/status/2125552581531336999"]
fetched_at: "2026-12-28T19:42:13.121188+00:00"
---

# Match3 Game in Unity

## 出来ること

- タイル状の盤面で同一アイテムを3つ以上そろえるMatch 3ゲームの構成を扱う。READMEでは、グリッド盤面、継承を使った異なるピース種別、障害物と新しいレベル、マッチ検出とピース消去、スコア画面を含むUIを挙げている。

## 目的・背景

- READMEは、Unityでのゲーム開発の入門題材として説明し、Kelley Heckerの「Building a Match 3 Game with Unity」コースを基にしたとしている。

## 依存関係

- Unity Input Systemを使用し、Active Input Handlingを「Input System Package (New)」に設定する。Unity HubからUnity 6000.3.29f1用のAndroid Build Support（SDK、NDK、OpenJDKを含む）、iOS Build Support、Mac Build Support（IL2CPP）をインストールする。

## 実行条件

- README記載の最低OSはAndroid 17（API 37、ARM64、OpenGL ES 3）、iOS 15.0（Metal）、macOS 15.0 Sequoia（Metal）で、各プラットフォームのスクリプティングバックエンドはIL2CPP。AndroidはGLES2のみの端末をサポートせず、VulkanやGLES 3.1/3.2は必須ではない。iOSの書き出しにはデバイスSDKと、生成したXcodeプロジェクトをビルド・署名する現行Xcodeが必要。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- Unity 6000.3.29f1を用意して必要なプラットフォーム用モジュールをUnity Hubから導入する。プロジェクトを開き、Active Input HandlingをInput System Package (New)に設定する。ビルドする場合はFile > Build ProfilesからAndroidまたはiOSのAssets/BuildProfiles内のプロファイルを選ぶ。各ビルドにはLevelSelect、Level01、Level02、Level03のシーンリストを使用する。macOSも同じシーンリストを使用する。

## 変更履歴

- 2026-12-28: 初回登録
