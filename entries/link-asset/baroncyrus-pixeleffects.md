---
name: "PixelFX for Unity"
genre: "link-asset"
url: "https://github.com/BaronCyrus/PixelEffects"
repo: "BaronCyrus/PixelEffects"
license: "MIT"
language: "C#"
archived: false
flags: ["unverified"]
risk_notes: "README記載の動作確認・互換性は作者による報告で、独立した実機検証ではありません。READMEでは200種が8 MB未満、中央値約2.7 MBとする一方、全効果を参照するPixelFxLibraryは1.7 GBになると説明しています。大容量の天候効果もあるため、利用対象のメモリ量は個別に確認してください。"
stars: 11
forks: 3
open_issues: 0
size_kb: 182742
created: "2026-11-10"
updated: "2026-11-10"
commits_30d: 0
commits_90d: 4
commit_cadence: "monthly"
type: "repo"
added: "2026-12-24"
first_seen: "2026-12-24"
sources: ["https://x.com/dextune/status/2136099590365646912"]
fetched_at: "2026-12-24T21:50:26.878396+00:00"
---

# PixelFX for Unity

## 出来ること

- READMEによると、244種のピクセルアート効果をUnityで使えます。各効果に切り出し済みスプライト、PixelFxAsset、Prefabが用意され、編集画面のギャラリーから配置できます。ループまたは一回再生、速度、色相、明るさを調整でき、Hitイベントで命中時刻や定格時間などを受け取れます。

## 目的・背景

- READMEでは、patch-gg/pixelfxの非公式Unity移植と説明されています。効果はpixelfx 0.3.1のコードからフレーム単位で焼き込んだものと作者が述べています。元版の実行時プロシージャル描画などは移植されていません。

## 依存関係

- README記載のUnityパッケージ依存はcom.unity.2d.sprite（Unity内蔵パッケージ、自動導入）です。再ベイクにはNode 18以降またはBunが必要で、追加依存はないとREADMEに記載されています。

## 実行条件

- README記載の最低バージョンはUnity 2022.3です。作者はUnity 6000.6.5f1とURP 17.6（macOS）で画面、命中イベント、オブジェクトプール、ギャラリーを検証したとしています。Unity 2022.3.62f2および6000.3.15f1ではインポートとコンパイルを確認したとの記載があります。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。
素材ライセンス: Unity移植コードと収録エフェクトはMIT。原作者Patchや派生元の表示はNOTICE.mdも確認。（確認日: 2026-12-25、出典: https://github.com/BaronCyrus/PixelEffects）
商用利用: MITの対象部分は商用利用・改変・再配布可。（確認日: 2026-12-25、出典: https://github.com/BaronCyrus/PixelEffects）
クレジット表記: 複製または重要部分に著作権表示と許諾文を含める。画面上の作者名表示とは別。（確認日: 2026-12-25、出典: https://github.com/BaronCyrus/PixelEffects）
対応ファイル形式: Unity用 .png、.asset、.prefab。（確認日: 2026-12-25、出典: https://github.com/BaronCyrus/PixelEffects）

## 最短手順

- UnityのWindow > Package Manager > + > Install package from git URL…を開き、`https://github.com/BaronCyrus/PixelEffects.git?path=/Packages/com.baroncyrus.pixelfx`を指定します。導入後はWindow > PixelFX Galleryから効果を検索し、シーンまたはHierarchyへドラッグして配置できます。

## 変更履歴

- 2026-12-24: 初回登録
