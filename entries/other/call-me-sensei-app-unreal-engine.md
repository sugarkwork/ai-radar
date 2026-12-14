---
name: "Unreal Engine 5.9 — Low-Spec Mobile & Unreal-as-a-Library Fork"
genre: "other"
url: "https://github.com/call-me-sensei-app/unreal-engine"
repo: "call-me-sensei-app/unreal-engine"
license: "unknown"
stars: 39
language: "C++"
created: "2026-12-13"
updated: "2026-12-14"
forks: 4
open_issues: 0
commits_30d: 6
commit_cadence: "weekly"
commits_90d: 6
size_kb: 601833
archived: false
flags: ["unverified"]
risk_notes: "実機ベンチマークや動作確認の数値はREADMEおよび投稿者の報告で、独立検証は未確認です。ライセンス欄は取得済みリポジトリ情報でunknownです。READMEはUnreal Engineソースコードと変更部分がUnreal Engine EULAに従い、利用形態によりロイヤリティまたはシート料金が発生し得ると記載しています。 GitHub APIでライセンスを確認できていません。"
type: "repo"
added: "2026-12-14"
first_seen: "2026-12-14"
sources: ["https://x.com/juminoz/status/2132077269476901133"]
fetched_at: "2026-12-14T07:42:31.283527+00:00"
---

# Unreal Engine 5.9 — Low-Spec Mobile & Unreal-as-a-Library Fork

## 出来ること

- READMEによると、UE 5.9を既存のAndroid、iOS、React Native、Expoアプリに組み込み、Android向けAARまたはiOS向けXCFrameworkとしてビルドするUEAL機能を追加しています。また、低スペックAndroid向けのTrimProfile、描画設定、メモリ警告処理、端末プロファイルなどを含むとしています。

## 目的・背景

- READMEは、2021年頃のエントリークラスAndroid端末を対象に、UE 5.9の実行サイズ、描画、メモリ使用を調整すること、および既存のモバイルアプリにUnrealの3D表示を組み込めるようにすることを目的として掲げています。

## 依存関係

- READMEに記載されたUEAL構成は、AndroidではAAR、iOSではXCFrameworkとpodspecを使い、Expo向けモジュールとサンプルも含みます。低スペックAndroid向け設定ではGLES 3.2、ASTCなどを記載しています。個別プロジェクトの全依存関係はここでは確認できません。

## 実行条件

- READMEの低スペックAndroid最適化の対象は、Android 11以降、2〜3 GB RAM、主にGLES 3.2のエントリークラス端末です。記載された端末ベンチマークはHuawei Nova 11 SE、Samsung Galaxy M32、Motorola Moto G71 5Gです。これらの性能値はREADMEに記載された作者側の報告です。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 最短手順

- READMEの記載例では、任意のプロジェクトのTarget.csから `ApplyTrimProfile("AndroidLowSpec2021");` を呼び出してTrimProfileを適用します。UEALは `-BuildAsLibrary` または `bBuildAsLibrary=True` を有効にする方式です。実際のビルド手順はREADMEが案内する `docs/LOW_SPEC_ANDROID_BENCHMARKS.md` および `docs/UNREAL_AS_A_LIBRARY.md` を参照してください。

## 変更履歴

- 2026-12-14: 初回登録
