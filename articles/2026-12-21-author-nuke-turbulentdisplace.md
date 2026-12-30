---
name: "Nuke用ノード TurbulentDisplace：導入手順と歪み設定"
genre: "article"
url: "https://vfx-desk.com/articles/nukepedia-turbulentdisplace"
published: "2026-12-21"
flags: []
type: "article"
added: "2026-12-30"
first_seen: "2026-12-30"
risk_notes: ""
sources: ["https://x.com/VFXDESK/status/2138081741315481807"]
fetched_at: "2026-12-30T23:30:39.817922+00:00"
---

# Nuke用ノード TurbulentDisplace：導入手順と歪み設定

## テーマ

- After EffectsのTurbulent Displaceを手本にした、Nuke用ノードTurbulentDisplaceの機能と導入手順。フラクタルノイズによる波打ち・膨らみ・ねじれ、maskによる適用範囲の指定を扱う。

## 著者の主張

- 記事では、歪みの種類やAmount、Size、Evolution、Cycle Evolution、Pinningなどの設定を紹介し、srcへ画像、maskへマットを接続する手順を説明している。導入はZIP内のgizmosフォルダを`.nuke`へコピーし、初回のみ`init.py`に`nuke.pluginAddPath('./gizmos/dt48plus')`を追加して、Nukeを再起動するという内容。記事はNuke 16.0以降が対象とし、作者はWindows上のNuke 16.0と17.1で試したとしている。

## 裏取り・注意点

- Nukepediaの配布ページにも機能、Nuke 16.0以降という要件、Windowsでの作者の試用報告、CPU/GPU対応、導入手順が掲載されている。作者の試用報告は独立した実測ではない。配布物はサインインが必要で、記事では取得していない。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事本文と公開日：[VFX DESK](https://vfx-desk.com/articles/nukepedia-turbulentdisplace)。配布ページ：[Nukepedia – TurbulentDisplace](https://www.nukepedia.com/tools/gizmos/transform/turbulentdisplace/)

## 変更履歴

- 2026-12-30: 初回登録
