---
name: "スマホ動画から部屋を Blender に作る手順"
genre: "article"
url: "https://vfx-desk.com/articles/yt-gvdww3smbmy"
published: "2026-12-21"
flags: ["unverified"]
risk_notes: "スキルの導入・実行や再構築結果は独立に確認されていない。精度と所要時間は作者・動画投稿者の報告で、実測による検証ではない。"
type: "article"
added: "2026-12-25"
first_seen: "2026-12-25"
sources: ["https://x.com/VFXDESK/status/2136341783554773008"]
fetched_at: "2026-12-25T12:16:14.724975+00:00"
---

# スマホ動画から部屋を Blender に作る手順

## テーマ

- スマホで撮影した部屋の動画から、Claude Code用スキル blender-anything を使って実寸の編集可能なBlenderシーンを組み立てる手順を、Bitwise AIの解説動画に沿って紹介する記事。

## 著者の主張

- 記事では、ゆっくり歩きながら床と寸法の分かる物を画面に入れて撮影し、Blender 5、ffmpeg、Python 3.10以上を用意してスキルを導入する流れを説明している。動画から重なりのあるコマを選び、各コマに目印を付けてカメラ位置を解き、既知の寸法で縮尺を決め、Python経由でBlenderシーンを作る。記事は、光や色を合わせ、レンダーと元映像を比較して修正する反復手順も紹介している。作例の解決コマ数、寸法差、作業時間などはスキル作者や動画投稿者が示した値として記載されている。

## 裏取り・注意点

- 記事ページには公開日2026-12-21と具体的な手順が記載されている。記事が参照する公式GitHub READMEとSKILL.mdも確認でき、必要環境や手順の根拠がある。一方、記事にある精度・所要時間は作者・動画投稿者の報告であり、記事筆者によるスキルの導入・実行や独立した実測ではない。作例での結果を一般的な再現性や精度の保証として扱わないこと。

対応言語: 不明（確認資料に明記なし）。
日本語対応: 不明（確認資料に明記なし）。

## 出典

- 記事: https://vfx-desk.com/articles/yt-gvdww3smbmy
公式README: https://github.com/TiElixir/blender-anything
公式手順書: https://github.com/TiElixir/blender-anything/blob/main/skills/blender-anything/SKILL.md

## 変更履歴

- 2026-12-25: 初回登録
